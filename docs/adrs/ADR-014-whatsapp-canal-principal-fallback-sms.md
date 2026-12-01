---
status: Accepted
date: 2023-09-12
deciders: Rafael Lima (CTO), Juliana Prado, Helena Duarte (CS)
supersedes: ADR-003
amends: ADR-005
depends_on: ADR-006
---

# ADR-014: WhatsApp como canal principal de lembrete com fallback para SMS

## Contexto

Desde 2020 o time já previa o WhatsApp como canal futuro ([ADR-005](ADR-005-sms-como-canal-de-lembrete.md)). Em setembro de 2023 (Slack #geral, 2023-09-12), após um piloto de dois meses em 40 clínicas, o resultado foi anunciado: as faltas caíram de 18% para 11%. O SMS era caro por mensagem e lido menos que o WhatsApp; o e-mail já se mostrara fraco ([ADR-003](ADR-003-lembrete-por-email-sincrono.md)).

## Opções consideradas

- **Ficar só no SMS.** Descartada: o SMS corresponde ao patamar de 18% do piloto — caro e com leitura menor que o WhatsApp.
- **WhatsApp via BSP (Business Solution Provider).** Descartada: o BSP cobra por mensagem em cima do que a Meta já cobra e adiciona mais um intermediário guardando dados de paciente.
- **WhatsApp direto pela Cloud API da Meta, com fallback para SMS.** Escolhida: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete; menos intermediários.

## Decisão

Tornar o **WhatsApp (Cloud API da Meta)** o **canal principal** de lembretes, com **fallback para SMS**. O WhatsApp só é usado para pacientes com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, o envio cai para o SMS. A implementação entrou como mais uma implementação da interface `CanalLembrete` ([ADR-006](ADR-006-interface-canal-de-lembrete.md)), com uma cadeia de fallback (`CanalComFallback`), quase sem tocar no job. Como desdobramento, o **canal de e-mail foi removido** dos lembretes em 2023-12-05 ([ADR-003](ADR-003-lembrete-por-email-sincrono.md) passa a Superseded).

## Consequências

**Positivas**
- Queda expressiva das faltas (18% → 11% no piloto).
- Reaproveitou a abstração de canais de 2020 — "a interface de 2020 se pagou".
- Cloud API direta: sem BSP intermediário cobrando por mensagem nem guardando dados de paciente.

**Negativas**
- Dependência da Cloud API da Meta e de templates aprovados; mudanças de política da Meta afetam o canal.
- O opt-in (`aceita_whatsapp`) precisa ser coletado e mantido (começou no painel; depois no app).
- Instabilidade do provedor de SMS (fallback) exigiu, em 2024, ajuste de timeout/tentativas/backoff dos jobs.

## Relações

- **Supersedes** [ADR-003: Lembrete de consulta por e-mail](ADR-003-lembrete-por-email-sincrono.md).
- **Amends** [ADR-005: Adoção do SMS como canal de lembrete (Twilio)](ADR-005-sms-como-canal-de-lembrete.md) — não revoga o SMS: rebaixa-o de canal principal para **fallback** do WhatsApp. A decisão da ADR-005 continua vigente (o SMS segue em uso), por isso a ADR-005 permanece **Accepted**.
- **Depends on** [ADR-006: Abstração dos canais de lembrete via interface `CanalLembrete`](ADR-006-interface-canal-de-lembrete.md).

## Evidências

- Commits `174d1ba` "feat: canal de whatsapp pela cloud api", `e1dc55f` "feat: opt-in de whatsapp no cadastro do paciente", `16d93d2` "feat: whatsapp como canal principal com fallback para sms", `0e38e8f` "test: fallback dos canais de lembrete", `5b4aca3` "chore: remove canal de e-mail dos lembretes".
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php` (`'canais' => ['whatsapp', 'sms']`), `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12) e `contexto/slack/arquitetura.md` (2020-03-10, origem da interface).
