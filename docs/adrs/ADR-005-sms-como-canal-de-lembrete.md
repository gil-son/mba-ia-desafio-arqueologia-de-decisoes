---
status: Accepted
date: 2020-03-10
deciders: Rafael Lima (CTO), Helena Duarte (CEO/CS), Marcos Teixeira
amended_by: ADR-014
---

# ADR-005: Adoção do SMS como canal de lembrete (provedor Twilio)

## Contexto

Em março de 2020 (Slack #arquitetura, 2020-03-10), a área de clínicas reportou que o e-mail não resolvia as faltas: "paciente não lê e-mail". Uma clínica mediu faltas de 22% em fevereiro. As clínicas pediam SMS (e, no futuro, WhatsApp). O time avaliou se não bastaria melhorar o e-mail (texto e horário, mandando 24h e 2h antes), mas concluiu que o problema não era horário — o paciente simplesmente não abre o e-mail.

## Opções consideradas

- **Continuar só no e-mail**, melhorando texto e horário dos envios. Descartada: não ataca a causa (o paciente não lê e-mail).
- **Adicionar SMS via provedor externo.** Escolhida. O WhatsApp oficial foi considerado burocrático demais para o momento e ficou para depois (ver [ADR-014](ADR-014-whatsapp-canal-principal-fallback-sms.md)).

Provedor de SMS: `Needs Input` sobre comparação formal entre provedores. A fonte registra apenas que Rafael olhou o **Twilio** por ter "API simples e número brasileiro"; não há registro de outros provedores avaliados.

## Decisão

Adotar o **SMS** como canal de lembrete, usando o **Twilio** como provedor externo. Num primeiro momento, o canal é único para todos e configurado no `.env` (não há escolha de canal por clínica). As credenciais do Twilio ficam no `.env` de produção.

## Consequências

**Positivas**
- Canal com leitura muito maior que o e-mail, atacando diretamente as faltas.
- Entregue rápido, primeiro nas três parceiras e depois no restante.

**Negativas**
- Custo por mensagem (diferente do e-mail, praticamente gratuito).
- Dependência de um provedor externo (Twilio), cuja instabilidade em 2024 exigiu ajuste de timeout/tentativas dos jobs.

## Relações

- **Relates to** [ADR-006: Abstração dos canais de lembrete via interface `CanalLembrete`](ADR-006-interface-canal-de-lembrete.md) — o SMS foi a primeira implementação concreta da interface decidida no mesmo dia.
- **Amended by** [ADR-014: WhatsApp como canal principal com fallback para SMS](ADR-014-whatsapp-canal-principal-fallback-sms.md) — em 2023 o SMS deixa de ser o canal principal e passa a atuar como **fallback** do WhatsApp. A decisão de usar o SMS (via Twilio) não é revogada; por isso esta ADR permanece **Accepted**.

## Evidências

- Commits `8aad430` "canal de sms (twilio)", `ecca671` "config dos lembretes no env".
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php` (bloco `sms`), `app/Lembretes/Telefone.php`.
- Rastro: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16).
