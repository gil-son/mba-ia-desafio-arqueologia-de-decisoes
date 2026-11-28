---
status: Accepted
date: 2020-02-12
deciders: Rafael Lima (CTO), Juliana Prado, Marcos Teixeira
---

# ADR-004: Fila assíncrona (Redis) com worker dedicado para os lembretes

## Contexto

Em fevereiro de 2020 (Slack #arquitetura, 2020-02-11), clínicas passaram a reclamar de lembretes enviados duas ou três vezes. A causa: o comando `lembretes:enviar` era síncrono (ver [ADR-003](ADR-003-lembrete-por-email-sincrono.md)) e, com mais clínicas e o SMTP da VPS lento à tarde, uma execução chegou a levar 14 minutos. Como o cron chama o comando a cada 10 minutos, a execução seguinte começava antes de a anterior terminar, e as duas pegavam os mesmos agendamentos.

O paliativo `withoutOverlapping` resolveria a duplicação, mas faria os lembretes atrasarem — não resolvia o tempo de envio.

## Opções consideradas

- **Driver de fila `database`.** Mais fácil (só a tabela `jobs`), mas o worker faz polling e lock na tabela o tempo todo, pesando no PostgreSQL, que já ficava apertado na VPS à tarde; havia ainda a dúvida de em qual schema a tabela ficaria.
- **SQS (AWS).** Boa opção, mas o time não estava na AWS; Rafael não quis abrir conta só para ter fila.
- **Redis + worker dedicado.** Container de Redis leve na VPS e um worker em container separado processando os jobs.

## Decisão

Tornar o envio de lembretes **assíncrono** usando **Redis como driver de fila** e um **worker dedicado** (container `worker`, com supervisor reiniciando se cair). O comando passa a se chamar `lembretes:enfileirar`: ele apenas seleciona o que precisa sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes` (separada da `default`). Uma trava no cache por agendamento evita despachar o mesmo lembrete duas vezes. O `withoutOverlapping` entra junto no agendamento do `enfileirar`.

## Consequências

**Positivas**
- O `enfileirar` passou a rodar em segundos (de ~14 min para ~3 s) e as reclamações de duplicidade cessaram.
- Introduziu a infraestrutura de filas que viria a ser reusada por outros processos.

**Negativas**
- Mais um componente para operar (Redis + worker + supervisor).
- O comportamento do job (timeout, tentativas, backoff) precisou ser afinado depois, quando o provedor de SMS ficou instável (tuning operacional, não arquitetural — ver lista de descartados no índice).

## Relações

- **Relates to** [ADR-003: Lembrete de consulta por e-mail](ADR-003-lembrete-por-email-sincrono.md).

## Evidências

- Commits `e4cf1d5` "redis e worker no docker-compose", `2fb26b9` "job de envio do lembrete", `d79772d` "lembretes:enviar vira lembretes:enfileirar", `6252025` "tabela de failed jobs", `8142e75` "evita lembrete duplicado na fila".
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `docker-compose.yml` (serviços `redis` e `worker`), `config/queue.php`.
- Rastro: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18).
