# HLD — Horalis (estado atual)

> Retrato do sistema como ele está no HEAD da `main`, conferido no código. Onde uma escolha tem ADR vigente, há link para ela em [docs/adrs/](adrs/README.md).

## 1. Objetivo técnico

O Horalis é um SaaS de agendamento para clínicas. Oferece um **painel web** para a recepção e os profissionais (marcação, agenda, pacientes, anexos, lista de espera) e uma **API REST** para o app do paciente (ver horários, marcar, listar e cancelar agendamentos). Além disso, envia **lembretes de consulta** aos pacientes por canais externos (WhatsApp/SMS). É multi-tenant: uma única aplicação atende centenas de clínicas, com os dados de cada clínica isolados logicamente por `tenant_id`.

## 2. Arquitetura geral

Monólito **PHP 8.2 / Laravel 10** ([ADR-001](adrs/ADR-001-monolito-laravel-blade.md)), servindo tanto o painel (Blade, renderização no servidor) quanto a API (`/api/v1`). O processamento de lembretes é **assíncrono**, via fila no Redis e um worker dedicado ([ADR-004](adrs/ADR-004-fila-assincrona-redis-worker.md)). A infraestrutura roda na AWS, com múltiplas instâncias da aplicação atrás de um load balancer ([ADR-009](adrs/ADR-009-migracao-para-aws-load-balancer.md)).

```
                         +-----------------------------+
   navegador (painel) -->|                             |--> PostgreSQL (RDS)
   app do paciente ----->|   Load Balancer --> nginx    |--> Redis (ElastiCache): fila, sessão, cache
                         |      --> app (PHP-FPM)       |--> S3: anexos (URL pré-assinada)
                         +--------------+--------------+
                                        |                 (externos)
            scheduler (schedule:work) --+--> fila Redis    WhatsApp Cloud API (Meta)
            worker (queue:work) --------+--> envia lembrete --> SMS (Twilio)
                                                            Sentry (erros)
```

## 3. Componentes

**Containers em execução** (`docker-compose.yml`; em produção, os equivalentes gerenciados na AWS):

- **nginx** — proxy/servidor web.
- **app** — aplicação Laravel em PHP-FPM (painel Blade + API `/api/v1`). Roda em múltiplas instâncias atrás do load balancer.
- **worker** — `php artisan queue:work redis --queue=notificacoes,default`: processa os jobs de lembrete.
- **scheduler** — `php artisan schedule:work`: dispara `lembretes:enfileirar` a cada 10 minutos (`withoutOverlapping`).
- **postgres** — banco relacional (RDS em produção), schema único com `tenant_id`.
- **redis** — fila, sessão e cache (ElastiCache em produção).
- **s3** — armazenamento de anexos (em dev, container compatível `adobe/s3mock`).

**Componentes internos da aplicação** (ver C4 nível 3 em [docs/c4/](c4/)): controllers do painel e da API `Api\V1`; middleware `IdentificarTenant`; multi-tenancy (`BelongsToTenant`, `TenantScope`, `TenantContext`); lembretes (`CanalLembrete`, `CanalComFallback`, `FabricaDeCanais`, canais WhatsApp/SMS, `EnviarLembreteAgendamento`); criptografia (`HashCpf` + casts `encrypted`); eventos/listeners de mudança de status e lista de espera.

## 4. Fluxo de requisição

**Painel (web):** navegador → load balancer → nginx → app (PHP-FPM). Middleware `auth` (sessão no Redis) autentica o usuário; `IdentificarTenant` define a clínica da requisição em `TenantContext` a partir de `users.tenant_id`. Os models com `BelongsToTenant` aplicam automaticamente o filtro por `tenant_id` (escopo global) ([ADR-013](adrs/ADR-013-schema-unico-tenant-id-escopo-global.md)). A resposta é uma view Blade.

**API (app do paciente):** `POST /api/v1/auth/token` autentica por e-mail/senha e devolve um token Sanctum ([ADR-008](adrs/ADR-008-autenticacao-api-com-sanctum.md)). As demais rotas passam por `auth:sanctum` + `tenant`; o tenant é identificado pelo dono do token. Respostas em JSON (API Resources).

**Lembretes (assíncrono):** o scheduler dispara `lembretes:enfileirar`, que seleciona agendamentos nas próximas 24h sem lembrete e enfileira um job `EnviarLembreteAgendamento` por lembrete na fila `notificacoes`. O worker processa o job, que resolve o canal (`FabricaDeCanais`): tenta WhatsApp (se o paciente tem `aceita_whatsapp`) e cai para SMS em caso de recusa/falha ([ADR-014](adrs/ADR-014-whatsapp-canal-principal-fallback-sms.md)), e grava `lembrete_enviado_em`.

## 5. Modelo de dados

Schema **único** no PostgreSQL. As tabelas comuns são `users` (equipe, com `tenant_id`) e `tenants` (clínicas). As tabelas de clínica carregam `tenant_id` e são filtradas pelo escopo global: `profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `pacientes`, `agendamentos`, `anexos`, `lista_espera`. Apoio: `personal_access_tokens` (Sanctum, com `expires_at`), `failed_jobs`, `password_resets`.

Campos sensíveis são cifrados em nível de aplicação ([ADR-012](adrs/ADR-012-criptografia-de-campo-cpf-notas.md)): `pacientes.cpf` e `agendamentos.notas_clinicas` (cast `encrypted`); `pacientes.cpf_hash` guarda o HMAC-SHA256 do CPF para busca; `pacientes.senha` é hash. Agendamento tem início/fim, status (agendado, confirmado, cancelado, faltou, realizado), `convenio` e `link_teleconsulta`.

## 6. Interfaces públicas

- **Painel web** (Blade), rotas em `routes/web.php`: `/login`, `/agenda`, `/agendamentos/novo` (criação e `PATCH .../{id}/status`), `/pacientes`, `/profissionais`, `/lista-espera`, `/anexos/{id}`, `/health`.
- **API REST `/api/v1`** (`routes/api.php`), para o app do paciente: `POST /auth/token`, `GET /horarios`, `GET|POST /agendamentos`, `DELETE /agendamentos/{id}`. Versionada na URL, com contrato estável ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)).
- **Integrações de saída:** WhatsApp Cloud API (Meta) e SMS (Twilio) para lembretes; S3 para anexos; Sentry para erros.

## 7. Escalabilidade

A aplicação escala horizontalmente (múltiplas instâncias atrás do load balancer — [ADR-009](adrs/ADR-009-migracao-para-aws-load-balancer.md)), o que exigiu tirar estado local das instâncias: sessão no Redis ([ADR-011](adrs/ADR-011-sessao-no-redis.md)) e anexos no S3 ([ADR-010](adrs/ADR-010-anexos-no-s3-url-pre-assinada.md)). Os lembretes são processados em background por um worker dedicado, desacoplando o envio do ciclo da requisição ([ADR-004](adrs/ADR-004-fila-assincrona-redis-worker.md)). A unificação em schema único ([ADR-013](adrs/ADR-013-schema-unico-tenant-id-escopo-global.md)) fez a migration rodar uma vez só, independentemente do número de clínicas — o tempo de deploy deixou de crescer com a base. O gargalo principal passa a ser o PostgreSQL compartilhado (RDS) e seu limite de conexões.

## 8. Segurança

- **Autenticação:** painel por sessão (e-mail/senha da equipe); API por token opaco Sanctum, revogável e com expiração ([ADR-008](adrs/ADR-008-autenticacao-api-com-sanctum.md)).
- **Isolamento entre clínicas:** escopo global por `tenant_id` em todos os models de clínica; a saída do escopo (SQL cru, `DB::table`, `withoutGlobalScopes`) é o ponto de risco, coberto por testes de isolamento.
- **Dados sensíveis (LGPD):** criptografia de campo de CPF e notas clínicas, com `cpf_hash` para busca ([ADR-012](adrs/ADR-012-criptografia-de-campo-cpf-notas.md)); chaves de criptografia e de hash fora do banco.
- **Anexos:** bucket S3 privado, download por URL pré-assinada de curta duração ([ADR-010](adrs/ADR-010-anexos-no-s3-url-pre-assinada.md)).

## 9. Observabilidade

- **Sentry** para captura e agrupamento de erros (`config/sentry.php`), peça central na detecção de incidentes (p. ex. o deploy de 2022).
- **Logs** da aplicação (`config/logging.php`); o `tenants:migrate` deixou de existir, mas o padrão de registrar tempo por operação ficou como aprendizado do postmortem.
- **Health check** em `GET /health`.
- Lacuna: não há evidência de métricas/tracing de negócio além do Sentry e dos logs.

## 10. Riscos

- **Fuga do escopo global de tenant.** Como o isolamento deixou de ser físico ([ADR-013](adrs/ADR-013-schema-unico-tenant-id-escopo-global.md)), uma consulta com SQL cru, `DB::table` ou `withoutGlobalScopes` pode cruzar dados entre clínicas. Mitigação atual: testes de isolamento e revisão; o risco é permanente e depende de disciplina.
- **PostgreSQL compartilhado como ponto único.** Com schema único, todas as clínicas dependem de uma mesma instância RDS; saturação de conexões ou de I/O afeta todos os tenants.
- **Deploy com migration em tabela grande.** Migrations continuam rodando no deploy; alterações pesadas (índices em tabelas grandes) ainda podem impactar, mesmo sem o problema de estado misto de antes.
- **Dependência de provedores externos.** WhatsApp (Meta) e SMS (Twilio): mudanças de política ou instabilidade afetam os lembretes; a cadeia de fallback reduz, mas não elimina, o impacto.
- **Gestão de chaves de criptografia.** Perda da chave inviabiliza a leitura de CPF/notas; é um ponto crítico operacional.
- **Compatibilidade retroativa da `/api/v1`.** Manter a v1 viva indefinidamente limita mudanças de contrato; uma eventual `v2` conviveria com a v1.
