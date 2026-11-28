---
status: Accepted
date: 2021-02-17
deciders: Rafael Lima (CTO), Beatriz Nogueira, Juliana Prado
---

# ADR-008: Autenticação da API com Laravel Sanctum (token opaco por dispositivo)

## Contexto

A API do app do paciente ([ADR-007](ADR-007-api-rest-versionada-na-url.md)) precisava de autenticação. Na discussão (Slack #arquitetura, 2021-02-17), Beatriz propôs JWT com a biblioteca `tymon/jwt-auth`, que usava em emprego anterior. Juliana levantou o problema de revogação: token JWT stateless é difícil de derrubar quando o paciente perde o celular ou a clínica o bloqueia. As saídas para o JWT (blacklist no cache ou token curto com refresh) acabariam "reinventando sessão em cima de JWT".

## Opções consideradas

- **JWT (`tymon/jwt-auth`), stateless.** Difícil de revogar; exigiria blacklist ou refresh para contornar.
- **Laravel Sanctum, token opaco guardado no banco.** Revogar é apagar a linha do token; é oficial do Laravel, uma dependência de terceiro a menos.

## Decisão

Autenticar a API com **Laravel Sanctum**, usando **um token opaco por dispositivo**, guardado no banco (`personal_access_tokens`). Revogação é apagar o registro do token. O app envia o slug da clínica no login e no header `X-Clinica`; o middleware ajusta o contexto da clínica antes do Sanctum.

## Consequências

**Positivas**
- Revogação trivial e imediata (apagar a linha).
- Solução oficial do Laravel, menos dependências de terceiros.

**Negativas**
- Cada requisição autenticada consulta o banco para validar o token (diferente do JWT stateless).
- O vínculo do token com a clínica precisou de cuidado no modelo multi-tenant: em 2022, após a unificação, o tenant passou a ser identificado pelo dono do token (commit `9356b12`), e em 2023 foi adicionada expiração aos tokens.

## Relações

- **Relates to** [ADR-007: API REST versionada na URL](ADR-007-api-rest-versionada-na-url.md).

## Evidências

- Commits `4381c6b` "feat(api): instala sanctum", `e75f608` "feat(api): login do paciente por token", `9356b12` "fix(api): tenant identificado pelo dono do token".
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `routes/api.php` (middleware `auth:sanctum`), `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`.
- Rastro: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
