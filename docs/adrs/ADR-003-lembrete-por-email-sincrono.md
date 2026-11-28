---
status: Superseded
date: 2019-06-04
deciders: Rafael Lima (CTO), Juliana Prado
superseded_by: ADR-014
---

# ADR-003: Lembrete de consulta por e-mail (SMTP, envio síncrono via cron)

## Contexto

O envio de um lembrete de consulta ao paciente fazia parte do escopo do MVP (ata de 2019-04-02). Em junho de 2019, com três clínicas parceiras no ar, o time implementou o lembrete. O canal escolhido foi o **e-mail**, pelo SMTP do provedor da VPS, que já estava disponível e não exigia contratar nada novo. No Slack (#arquitetura, 2019-06-03), Rafael registrou: "por enquanto síncrono mesmo, são 3 clínicas".

## Opções consideradas

- **E-mail por SMTP, envio síncrono dentro de um comando agendado no cron.** Simples, sem dependência externa nova.
- Outros canais (SMS/WhatsApp): `Needs Input` — não há registro de que tenham sido avaliados em 2019. A necessidade de outros canais só apareceu em 2020 (ver [ADR-005](ADR-005-sms-como-canal-de-lembrete.md)).

## Decisão

Enviar o lembrete por **e-mail**, de forma **síncrona**, a partir do comando `php artisan lembretes:enviar`, agendado para rodar a cada 10 minutos. O comando percorre as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail na hora pelo SMTP e grava `lembrete_enviado_em`.

## Consequências

**Positivas**
- Lembrete funcionando dentro do MVP, sem infraestrutura adicional.

**Negativas**
- O envio síncrono não escala: em 2020, com mais clínicas e o SMTP lento à tarde, a execução passou a demorar mais que o intervalo do cron e gerou lembretes duplicados — o que motivou [ADR-004](ADR-004-fila-assincrona-redis-worker.md).
- O e-mail se mostrou um canal fraco (o paciente não lê), com faltas altas; isso levou primeiro ao SMS ([ADR-005](ADR-005-sms-como-canal-de-lembrete.md)) e depois ao WhatsApp. O canal de e-mail foi removido em 2023 (ver [ADR-014](ADR-014-whatsapp-canal-principal-fallback-sms.md)).

## Relações

- **Relates to** [ADR-004: Fila assíncrona com worker dedicado](ADR-004-fila-assincrona-redis-worker.md).
- **Superseded by** [ADR-014: WhatsApp como canal principal com fallback para SMS](ADR-014-whatsapp-canal-principal-fallback-sms.md).

## Evidências

- Commits `2187466` "lembrete de consulta por email", `4115d91` "nao mandar lembrete pra agendamento cancelado".
- Arquivos: `config/lembretes.php` (antecedência de 24h), `app/Console/Kernel.php` (agendamento), `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2019-06-03) e `docs/ARQUITETURA.md` (seção "Lembretes").
