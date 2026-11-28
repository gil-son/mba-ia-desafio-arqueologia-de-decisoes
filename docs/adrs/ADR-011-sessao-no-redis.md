---
status: Accepted
date: 2021-08-10
deciders: Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
depends_on: ADR-009
---

# ADR-011: Sessão da aplicação no Redis

## Contexto

No mesmo dia do problema dos anexos (Slack #arquitetura, 2021-08-10), apareceu outra reclamação ligada às múltiplas instâncias ([ADR-009](ADR-009-migracao-para-aws-load-balancer.md)): usuários do painel sendo deslogados "do nada". Causa: a sessão ficava em arquivo (`storage/framework/sessions`), local a cada instância. Ao ser roteado para outra instância pelo balanceador, o usuário perdia a sessão.

## Opções consideradas

- **Manter a sessão em arquivo.** Não funciona com múltiplas instâncias (cada uma tem seus arquivos de sessão).
- **Sessão em um store compartilhado (Redis).** O Redis já existia no ambiente (ElastiCache), usado para a fila ([ADR-004](ADR-004-fila-assincrona-redis-worker.md)).

## Decisão

Mover a sessão para o **Redis**, reusando a conexão já existente (`SESSION_DRIVER=redis`). Nenhuma infraestrutura nova foi necessária.

## Consequências

**Positivas**
- Sessão compartilhada entre instâncias; fim dos logouts ao trocar de instância.
- Reuso do Redis já disponível, sem novo componente.

**Negativas**
- A disponibilidade do login do painel passa a depender do Redis.

## Relações

- **Depends on** [ADR-009: Migração da VPS para a AWS com load balancer](ADR-009-migracao-para-aws-load-balancer.md) — o problema de sessão só surge com múltiplas instâncias.

## Evidências

- Commit `4e96d46` "feat: sessões no redis".
- Arquivos: `config/session.php` (driver), `config/database.php` (conexão Redis), `.env.example` (`SESSION_DRIVER`).
- Rastro: `contexto/slack/arquitetura.md` (2021-08-10, mensagens de Rafael e Juliana sobre sessão em arquivo).
