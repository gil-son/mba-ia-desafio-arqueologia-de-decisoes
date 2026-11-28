---
status: Accepted
date: 2021-02-17
deciders: Rafael Lima (CTO), Beatriz Nogueira, Marcos Teixeira
---

# ADR-007: API REST versionada na URL (`/api/v1`) para o app do paciente

## Contexto

No início de 2021 (Slack #arquitetura, 2021-02-17), Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então tudo era Blade ([ADR-001](ADR-001-monolito-laravel-blade.md)); o app precisaria de uma API. Um ponto crítico: aplicativos de loja não podem ser forçados a atualizar, então haveria pacientes com versões antigas instaladas por meses, e a API não poderia quebrar contrato com eles.

## Opções consideradas

- **REST com a versão na URL (`/api/v1/...`).** Fácil de enxergar no log e de rotear; no app, basta a base URL. Se o contrato mudar muito, nasce `/api/v2` e a `v1` continua viva até o público atualizar.
- **Versão no header.** Considerada "mais correta" por Beatriz, mas menos visível no log e no roteamento.

## Decisão

Expor uma **API REST versionada na URL**, começando em **`/api/v1`**, hospedada **dentro do mesmo monólito** (em `routes/api.php`), e não quebrar o contrato de uma versão publicada: mudanças incompatíveis virariam uma nova versão. A autenticação dessa API é tratada em [ADR-008](ADR-008-autenticacao-api-com-sanctum.md).

## Consequências

**Positivas**
- Contrato estável para apps instalados; a `v1` segue atendendo no HEAD.
- Versão visível no log e simples de rotear.
- Decisão validada na prática: em 2023, o app 3.0 continuou usando a `/api/v1`, sem precisar de `v2` (Slack #arquitetura, 2023-08-01).

**Negativas**
- Manter a `v1` viva indefinidamente impõe compatibilidade retroativa a cada mudança.
- A API no mesmo monólito compartilha o ciclo de vida e o deploy do painel.

## Relações

- **Relates to** [ADR-008: Autenticação da API com Laravel Sanctum](ADR-008-autenticacao-api-com-sanctum.md).

## Evidências

- Commits `e75f608` "feat(api): login do paciente por token", `c1f87bc` "feat(api): horários livres do profissional", `5d1b376` "feat(api): agendamentos do paciente", `b267361` "feat(api): cancelamento pelo app".
- Arquivos: `routes/api.php` (grupo `prefix('v1')`), `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php`.
- Rastro: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24 e 2023-08-01).
