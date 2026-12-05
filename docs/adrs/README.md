# Decisões arquiteturais do Horalis (ADRs)

Este índice reúne as decisões arquiteturais reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). Cada ADR cita as evidências em que se apoia e marca como **Needs Input** o que as fontes não respondem.

As decisões são numeradas em ordem cronológica da **data da decisão**. Decisões tomadas no mesmo dia (p. ex. ADR-001/002, 005/006, 007/008, 010/011) podem aparecer em qualquer ordem entre si.

## Linha do tempo

| # | Decisão | Status | Data | Link |
|---|---------|--------|------|------|
| 001 | Monólito Laravel com telas em Blade (SSR) | Accepted | 2019-04-02 | [ADR-001](ADR-001-monolito-laravel-blade.md) |
| 002 | Isolamento multi-tenant por um schema por clínica | Superseded | 2019-04-02 | [ADR-002](ADR-002-isolamento-schema-por-clinica.md) |
| 003 | Lembrete de consulta por e-mail (SMTP síncrono via cron) | Superseded | 2019-06-04 | [ADR-003](ADR-003-lembrete-por-email-sincrono.md) |
| 004 | Fila assíncrona (Redis) com worker dedicado | Accepted | 2020-02-12 | [ADR-004](ADR-004-fila-assincrona-redis-worker.md) |
| 005 | Adoção do SMS como canal de lembrete (Twilio) | Accepted | 2020-03-10 | [ADR-005](ADR-005-sms-como-canal-de-lembrete.md) |
| 006 | Abstração dos canais via interface `CanalLembrete` | Accepted | 2020-03-10 | [ADR-006](ADR-006-interface-canal-de-lembrete.md) |
| 007 | API REST versionada na URL (`/api/v1`) | Accepted | 2021-02-17 | [ADR-007](ADR-007-api-rest-versionada-na-url.md) |
| 008 | Autenticação da API com Laravel Sanctum | Accepted | 2021-02-17 | [ADR-008](ADR-008-autenticacao-api-com-sanctum.md) |
| 009 | Migração da VPS para a AWS com load balancer | Accepted | 2021-06-07 | [ADR-009](ADR-009-migracao-para-aws-load-balancer.md) |
| 010 | Armazenamento de anexos no S3 com URL pré-assinada | Accepted | 2021-08-10 | [ADR-010](ADR-010-anexos-no-s3-url-pre-assinada.md) |
| 011 | Sessão da aplicação no Redis | Accepted | 2021-08-10 | [ADR-011](ADR-011-sessao-no-redis.md) |
| 012 | Criptografia de campo (CPF e notas clínicas) + hash de CPF | Accepted | 2022-05-04 | [ADR-012](ADR-012-criptografia-de-campo-cpf-notas.md) |
| 013 | Unificação em schema único com `tenant_id` e escopo global | Accepted | 2022-05-20 | [ADR-013](ADR-013-schema-unico-tenant-id-escopo-global.md) |
| 014 | WhatsApp como canal principal com fallback para SMS | Accepted | 2023-09-12 | [ADR-014](ADR-014-whatsapp-canal-principal-fallback-sms.md) |

## Grafo de relações

```mermaid
flowchart TD
    ADR001["ADR-001<br/>Monólito Laravel + Blade"]
    ADR002["ADR-002<br/>Schema por clínica<br/><i>Superseded</i>"]
    ADR003["ADR-003<br/>Lembrete por e-mail<br/><i>Superseded</i>"]
    ADR004["ADR-004<br/>Fila Redis + worker"]
    ADR005["ADR-005<br/>SMS (Twilio)"]
    ADR006["ADR-006<br/>Interface CanalLembrete"]
    ADR007["ADR-007<br/>API REST /api/v1"]
    ADR008["ADR-008<br/>Auth com Sanctum"]
    ADR009["ADR-009<br/>Migração para AWS"]
    ADR010["ADR-010<br/>Anexos no S3"]
    ADR011["ADR-011<br/>Sessão no Redis"]
    ADR012["ADR-012<br/>Criptografia de campo"]
    ADR013["ADR-013<br/>Schema único + tenant_id"]
    ADR014["ADR-014<br/>WhatsApp principal"]

    ADR013 -->|supersedes| ADR002
    ADR014 -->|supersedes| ADR003
    ADR014 -->|amends| ADR005
    ADR013 -->|depends on| ADR012
    ADR014 -->|depends on| ADR006
    ADR010 -->|depends on| ADR009
    ADR011 -->|depends on| ADR009
    ADR005 -->|relates to| ADR006
    ADR008 -->|relates to| ADR007
    ADR004 -->|relates to| ADR003
```

> Cada seta corresponde a uma relação declarada nos metadados das ADRs do par; e toda relação declarada nos metadados tem uma seta aqui.

## Candidatos avaliados que **não** viraram ADR

A regra dos 3 Es: para merecer uma ADR, a decisão precisa ser **estrutural** (afeta a arquitetura), **evidente** (há uma escolha deliberada, com um porquê que vale preservar) e **estável** (não é um experimento de vida curta). Cada item abaixo falha em pelo menos um dos Es.

| Candidato | Evidência | Por que não é ADR (3 Es) |
|-----------|-----------|--------------------------|
| **POC de busca com Laravel Scout + Meilisearch** | commits `a08461f`, `0494bd3`, `8629f57` e os reverts `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05 a 2023-06) | Falha em **estável**: foi um teste explícito de duas semanas, revertido ("não compensou", a busca no banco dá conta). Não deixou estrutura no HEAD. A *decisão de não adotar* também não é matéria de ADR aqui. |
| **Upgrades de framework (Laravel 6→8→9→10, PHP 7.4→8.2)** | commits `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | Falha em **estrutural**: manutenção evolutiva recorrente que acompanha o framework; não altera a arquitetura do sistema. |
| **Troca do php-cs-fixer pelo Pint** | commit `d179407` (+ `97ab0bf`); `contexto/slack/geral.md` (2023-01-10) | Falha em **estrutural**: ferramenta de formatação de código, sem efeito na arquitetura. |
| **Passar a versionar o `composer.lock`** | `contexto/slack/arquitetura.md` (2023-07-05) | Falha em **estrutural/evidente**: boa prática padrão de projetos PHP, sem alternativas reais a deliberar. |
| **Ajuste de timeout/tentativas/backoff dos jobs** | commit `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | Falha em **estrutural**: tuning operacional dentro de uma decisão já tomada (a fila, [ADR-004](ADR-004-fila-assincrona-redis-worker.md)). |
| **Escolha do PostgreSQL como banco (2019)** | commit `c5c258b`; `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2) | Falha em **evidente**: estrutural e estável, mas foi uma escolha-padrão sem deliberação registrada ("o Rafael já deixou configurado"); não há alternativas pesadas nem um porquê a preservar. |

## Observações

- **Needs Input** aparece em ADRs onde as fontes não respondem o porquê ou as alternativas — p. ex. [ADR-009](ADR-009-migracao-para-aws-load-balancer.md) (a discussão que escolheu a AWS não foi preservada), [ADR-005](ADR-005-sms-como-canal-de-lembrete.md) (comparação entre provedores de SMS) e [ADR-010](ADR-010-anexos-no-s3-url-pre-assinada.md) (as fontes não mostram outras opções de armazenamento compartilhado avaliadas além do S3).
- **Divergência de fontes** registrada em [ADR-013](ADR-013-schema-unico-tenant-id-escopo-global.md): a ata de 2022-05-20 atribui a unificação ao problema de deploy; uma mensagem posterior no Slack a atribui à economia de RDS. Adotou-se a ata (registro contemporâneo da decisão).
