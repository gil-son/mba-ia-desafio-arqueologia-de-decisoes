# Horalis — Arqueologia de Decisões

Este repositório é a entrega do desafio **"Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA"**. O objetivo foi reconstruir, a partir do código, do histórico do git e de rastros incompletos (atas, e-mail, Slack, postmortem), as decisões arquiteturais do Horalis entre 2019 e 2025, além de retratar a arquitetura de hoje — **sem inventar nada**: o que não tem prova vira `Needs Input`.

> O enunciado original do desafio está no repositório base: <https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes>.

## Onde está cada parte da entrega

| Entrega | Caminho |
|---------|---------|
| Índice das decisões (linha do tempo, grafo, descartados) | [`docs/adrs/README.md`](docs/adrs/README.md) |
| ADRs (001 a 014) | [`docs/adrs/`](docs/adrs/) |
| HLD do estado atual | [`docs/HLD.md`](docs/HLD.md) |
| Diagramas C4 (níveis 1, 2 e 3) | [`docs/c4/`](docs/c4/) |

### Ordem de leitura sugerida

1. **[`docs/adrs/README.md`](docs/adrs/README.md)** — a porta de entrada: linha do tempo das 14 ADRs, o grafo de relações e os candidatos que avaliei e concluí que não pediam ADR.
2. **As ADRs em ordem** — cada uma é uma decisão única, com contexto, opções, decisão, consequências e evidências (commit + arquivo + rastro). Comece pelas de 2019 (monólito e multi-tenancy) e siga a linha do tempo até o WhatsApp em 2023.
3. **[`docs/HLD.md`](docs/HLD.md)** — como o sistema está hoje (HEAD), com links para as ADRs vigentes.
4. **[`docs/c4/`](docs/c4/)** — contexto, containers e componentes do estado atual, em PlantUML (lib C4).

## Ferramentas de IA usadas e o papel de cada uma

- **Claude Code (Opus) — ferramenta principal.** Leitura do código no HEAD, navegação pelo `git log`/`git show`, cruzamento de commits com os rastros de `contexto/`, redação dos artefatos (ADRs, índice, HLD, C4) e verificação mecânica das evidências (`git cat-file -e` para hashes, `git log` para caminhos). Também rodei o `-checkonly` do PlantUML aqui para validar os diagramas.
- **Plugins de ADR e de C4 do curso** (`devfullcycle/claude-mkt-place`) — usados como ponto de partida de formato. O gerador de ADR entrega um bom rascunho, mas precisei adaptá-lo ao que o desafio pede: corpo em português, mas com os **status em inglês** (Accepted, Superseded…) e a marcação **Needs Input** preservada, data no formato **AAAA-MM-DD** e **citação obrigatória de commit e arquivo** (que o gerador não faz por padrão). O gerador de C4 parte de um FDD, que este repositório não tem; no lugar do FDD, alimentei-o com o HLD e o inventário de decisões.

## Como organizei a investigação

A ordem importou porque as fontes se contradizem e se complementam:

1. **Comecei pelos rastros**, na ordem que o `contexto/LEIA-ME.md` sugere, para montar a narrativa do "porquê": kickoff (2019), Slack `#arquitetura` e `#geral`, e-mail da DPO (2022), ata de tenancy (2022) e o postmortem (2022).
2. **Li o `git log` inteiro** (163 commits, 2019–2025) e marquei os commits que implementam cada decisão, anotando datas.
3. **Cruzei cada decisão** contra o código no HEAD para saber o que ainda está vigente e o que foi desfeito (p. ex. o schema por clínica foi removido no commit `827b1b7`).
4. **Montei um inventário** separando (a) o que vira ADR, (b) o que não vira (regra dos 3 Es), (c) onde falta fonte (`Needs Input`) e (d) onde as fontes divergem.
5. **Escrevi as ADRs em ordem cronológica**, depois o índice, o HLD (conferido no HEAD) e por fim os C4, rodando o `-checkonly` do PlantUML já no primeiro nível.
6. **Verifiquei as restrições**: todo hash citado existe no fork, todo caminho existe no histórico, e nada mudou fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md`.

## Prompts que escrevi/adaptei

Prompt de **investigação cruzada** de uma decisão (usado para cada candidato):

```text
Você é um arqueólogo de decisões. Para a decisão "<decisão>":
1. Liste os commits do git log que a implementam (hash curto + mensagem + data).
2. Aponte, nos rastros (contexto/, ARQUITETURA.md, postmortems/), a PRIMEIRA
   menção ao porquê e às alternativas. Cite arquivo e data.
3. Confirme no código do HEAD se a decisão ainda está vigente ou foi desfeita
   (cite o arquivo/commit que prova).
4. Para CADA afirmação de "porquê", diga de qual fonte ela saiu. Se não houver
   fonte, marque como Needs Input — NÃO invente motivo plausível.
5. Se duas fontes discordarem do motivo, mostre as duas e não decida ainda.
```

Prompt de **geração da ADR** no formato do desafio (adaptado do plugin de ADR):

```text
Escreva uma ADR em MADR para a decisão abaixo, em docs/adrs/ADR-NNN-<kebab>.md.
Regras NÃO negociáveis:
- Corpo em português; títulos: Contexto, Opções consideradas, Decisão, Consequências
  (positivas e negativas).
- Metadados no topo: status em INGLÊS (Proposed/Accepted/Rejected/Deprecated/Superseded)
  e date: AAAA-MM-DD, igual à data de um commit OU rastro citado na ADR.
- Seção Evidências com >= 1 hash de commit e >= 1 caminho de arquivo que EXISTAM no fork.
- Relações com o termo exato (supersedes/superseded by/amends/amended by/depends on/relates to) + link.
- Onde a fonte não responde o porquê/alternativas, escreva "Needs Input: <o que falta>".
Entrada: <contexto, commits, rastros e divergências do prompt anterior>
```

## Erros concretos da IA que peguei (e como corrigi)

1. **A IA atribuiu a unificação do banco à "economia no RDS".** Lendo o Slack `#geral` de 2023-10-17 ("a unificação do banco foi pra economizar no RDS"), a primeira versão afirmava que o motivo da mudança foi reduzir custo.
   - *Evidência que denunciou:* a ata de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`), contemporânea à decisão, diz que o motivo foi o problema de **deploy/migração** e registra Rafael pedindo "para não vender a mudança internamente como economia, porque o motivo é o deploy".
   - *Correção:* a economia virou **consequência**, não motivo, e a contradição foi registrada como **divergência** na [ADR-013](docs/adrs/ADR-013-schema-unico-tenant-id-escopo-global.md), adotando a ata por ser o registro da reunião de decisão.

2. **A IA descreveu o multi-tenancy atual como "um schema por clínica".** O `docs/ARQUITETURA.md` (de 2019) descreve o isolamento por schema com `tenants:migrate`, e a IA levou isso para o HLD como se fosse o estado atual.
   - *Evidência que denunciou:* o código no HEAD — `app/Tenancy/TenantScope.php` filtra por `tenant_id`, e o commit `827b1b7` "refactor: remove schema por clínica" apagou o middleware `DefinirSchemaTenant` e as migrations de tenant.
   - *Correção:* o HLD passou a retratar **schema único com `tenant_id`**, a [ADR-002](docs/adrs/ADR-002-isolamento-schema-por-clinica.md) ficou **Superseded** e o `docs/ARQUITETURA.md` foi tratado como fonte histórica, não como retrato de hoje.

3. **A IA manteve o e-mail como canal de lembrete atual.** Como o `ARQUITETURA.md` e os primeiros commits falam de lembrete por e-mail, a IA listou o e-mail entre os canais vigentes.
   - *Evidência que denunciou:* o commit `5b4aca3` "chore: remove canal de e-mail dos lembretes" e o `config/lembretes.php` atual (`'canais' => ['whatsapp', 'sms']`).
   - *Correção:* HLD e C4 descrevem apenas WhatsApp (principal) e SMS (fallback); o e-mail aparece só na história (ADR-003, Superseded).

> Salvaguarda de processo: toda vez que a IA citou um hash, rodei `git cat-file -e <hash>`; um hash inventado foi pego exatamente assim e substituído por um real antes de entrar em qualquer ADR.
