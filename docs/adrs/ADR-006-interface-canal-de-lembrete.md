---
status: Accepted
date: 2020-03-10
deciders: Rafael Lima (CTO), Marcos Teixeira
---

# ADR-006: Abstração dos canais de lembrete via interface `CanalLembrete`

## Contexto

Ao adicionar o SMS ([ADR-005](ADR-005-sms-como-canal-de-lembrete.md)), o time sabia que novos canais viriam ("e um dia vai ter WhatsApp, deixa preparado" — Helena, Slack #arquitetura 2020-03-10). A pergunta de projeto era: o job de lembrete deveria chamar o Twilio diretamente, ou deveria haver uma abstração de canal?

## Opções considerada

- **O job chama o provedor diretamente** (ex.: Twilio dentro do job). Simples agora, mas acopla o job a cada provedor e dificulta somar canais depois.
- **Uma interface de canal** (`CanalLembrete`), com cada meio de envio sendo uma implementação. O job passa a depender da abstração, não do provedor.

## Decisão

Criar a interface **`CanalLembrete`** com a operação de enviar uma mensagem a um paciente. O e-mail e o SMS passam a ser implementações dela; quando vier o WhatsApp, será "só mais uma". O job de lembrete depende da interface, resolvida por injeção de dependência. A escolha do canal é, neste momento, global e configurada no `.env`.

## Consequências

**Positivas**
- Desacopla o job dos provedores concretos; adicionar um canal não exige mexer no job.
- Essa decisão "se pagou" em 2023, quando o WhatsApp entrou como mais uma implementação, com um encadeamento de fallback, quase sem tocar no job ([ADR-014](ADR-014-whatsapp-canal-principal-fallback-sms.md)).

**Negativas**
- Uma camada de indireção a mais para entender o fluxo de envio.
- A interface evoluiu ao longo do tempo (hoje expõe também `nome()` e `aceita()`), o que exige manter todas as implementações em dia.

## Relações

- **Relates to** [ADR-005: Adoção do SMS como canal de lembrete](ADR-005-sms-como-canal-de-lembrete.md).
- **Relates to** [ADR-014: WhatsApp como canal principal com fallback para SMS](ADR-014-whatsapp-canal-principal-fallback-sms.md) — o WhatsApp e a cadeia de fallback dependem desta interface.

## Evidências

- Commit `850b301` "interface de canal pros lembretes".
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Jobs/EnviarLembreteAgendamento.php` (recebe `CanalLembrete`).
- Rastro: `contexto/slack/arquitetura.md` (2020-03-10, mensagens de Rafael sobre a interface).
