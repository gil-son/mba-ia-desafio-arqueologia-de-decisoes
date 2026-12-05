---
status: Accepted
date: 2021-06-07
deciders: Rafael Lima (CTO), Thiago Fonseca
---

# ADR-009: Migração da VPS para a AWS com múltiplas instâncias atrás de load balancer

## Contexto

Até 2021 a produção rodava numa única VPS (nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor), conforme `docs/ARQUITETURA.md`. Com o crescimento da base de clínicas, o time migrou a infraestrutura para a AWS. O marco é registrado no Slack #arquitetura (2021-06-07): "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". Pouco antes, a aplicação já havia sido preparada para rodar atrás de um balanceador (commit `69b2887`, 2021-05-11) e, em seguida, o scheduler ganhou um container próprio (commit `d93c79b`).

## Opções consideradas

- **Permanecer na VPS única.** Limita a escala (tudo num servidor) e a disponibilidade (ponto único de falha).
- **Migrar para a AWS**, com PostgreSQL gerenciado (RDS), Redis gerenciado (ElastiCache) e múltiplas instâncias da aplicação atrás de um load balancer.

`Needs Input`: as fontes recuperadas registram o **resultado** da migração (o anúncio de conclusão) e a preparação para o balanceador, mas não a discussão que pesou AWS contra outras nuvens, nem o detalhe do dimensionamento. A decisão de "ir para a nuvem um dia" aparece de passagem já em 2020 ("se um dia a gente for pra lá a gente revê" — Slack 2020-02-12), mas o porquê detalhado da escolha pela AWS não foi preservado.

## Decisão

Migrar a infraestrutura de produção para a **AWS**: banco no **RDS** (PostgreSQL gerenciado), cache/fila no **ElastiCache** (Redis gerenciado; a sessão só migra para o Redis depois, em [ADR-011](ADR-011-sessao-no-redis.md)), e a **aplicação e o worker em múltiplas instâncias atrás de um load balancer**. O scheduler passa a rodar em container próprio. A VPS e o `scripts/deploy.sh` são aposentados.

## Consequências

**Positivas**
- Escala horizontal da aplicação (mais de uma instância) e serviços gerenciados para banco e Redis.
- Base para absorver o crescimento até centenas de clínicas.

**Negativas**
- Rodar em múltiplas instâncias expôs estado local que antes "funcionava por acaso": anexos em disco local e sessão em arquivo passaram a falhar ao alternar instâncias, o que motivou [ADR-010](ADR-010-anexos-no-s3-url-pre-assinada.md) e [ADR-011](ADR-011-sessao-no-redis.md).
- Mais superfície de operação (serviços gerenciados, limites de conexão do RDS).

## Relações

- **Relates to** [ADR-010: Armazenamento de anexos no S3](ADR-010-anexos-no-s3-url-pre-assinada.md).
- **Relates to** [ADR-011: Sessão da aplicação no Redis](ADR-011-sessao-no-redis.md).

## Evidências

- Commits `69b2887` "chore: configuração para rodar atrás do load balancer", `cad4e26` "chore: remove script de deploy da vps", `d93c79b` "feat(infra): scheduler em contêiner próprio".
- Arquivos: `config/database.php` (conexão PostgreSQL/RDS), `docker-compose.yml` (serviços `scheduler`, `worker`), `docs/ARQUITETURA.md` (seção "Infraestrutura", estado anterior na VPS).
- Rastro: `contexto/slack/arquitetura.md` (2021-06-07).
