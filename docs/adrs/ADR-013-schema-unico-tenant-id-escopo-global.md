---
status: Accepted
date: 2022-05-20
deciders: Rafael Lima (CTO), Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
supersedes: ADR-002
depends_on: ADR-012
---

# ADR-013: Unificação do multi-tenancy em schema único com `tenant_id` e escopo global

## Contexto

O modelo de um schema por clínica ([ADR-002](ADR-002-isolamento-schema-por-clinica.md)) causou, em 2022-04-12, um incidente de 5h30: a release do campo `convenio` exigia uma migration que o `tenants:migrate` rodou schema a schema em 380 clínicas, e as clínicas ainda não migradas ficaram com erro 500 enquanto o código novo já estava no ar (`docs/postmortems/2022-04-12-deploy-travado.md`). O postmortem gerou a ação "avaliar o modelo de multi-tenancy", discutida na reunião de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`).

Dois problemas qualquer opção precisava resolver:
1. o tempo de migration cresce com o número de clínicas (380 então, previsão de passar de 600 até o fim de 2023);
2. durante o deploy existe um estado misto, com parte das clínicas num schema e parte no outro.

## Opções consideradas

- **(a) Manter schema por clínica, migrando em paralelo.** Reduziria o tempo (de 5h30 para ~50 min com 8 processos), mas não muda a natureza: o tempo ainda cresce com o número de clínicas, o estado misto persiste e o paralelismo é limitado pela carga do banco em horário de uso. Descartada.
- **(b) Um banco por clínica.** Piora a migração (380 bancos em vez de 380 schemas) e multiplica conexões, com o limite do RDS já sendo preocupação. Descartada.
- **(c) Schema único com Row Level Security (RLS) do PostgreSQL.** Conflita com o pool de conexões (variável de sessão por request, risco de uma requisição herdar a clínica da anterior) e ninguém no time dominava RLS. Descartada, mas registrada como revisitável no futuro.
- **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.** Escolhida.

## Decisão

Unificar os dados num **schema único**, com **`tenant_id`** em todas as tabelas de clínica. Uma trait (`BelongsToTenant`) aplica um **escopo global** que filtra por `tenant_id` e preenche o campo na criação; um middleware (`IdentificarTenant`) define a clínica da requisição a partir do usuário logado (ou do dono do token, na API), e os jobs carregam o `tenant_id`. O comando `tenants:migrate` deixa de existir — volta a ser `php artisan migrate`.

A migração só aconteceria **depois** da criptografia de campo em produção ([ADR-012](ADR-012-criptografia-de-campo-cpf-notas.md)), por exigência da DPO.

## Divergência de fontes sobre o motivo

Há divergência sobre **por que** a base foi unificada:

- **Ata da reunião de decisão (2022-05-20):** o motivo é o **problema de deploy/migração** (tempo que cresce com as clínicas e estado misto). A economia de infraestrutura é citada como "efeito colateral bem-vindo" e o próprio Rafael pediu "para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **Slack #geral (2023-10-17), Helena, ~17 meses depois, de memória:** "a unificação do banco foi pra economizar no RDS", com Thiago confirmando que a conta caiu.

**Fonte adotada: a ata de 2022-05-20.** É o registro contemporâneo da reunião em que a decisão foi tomada, lista as opções e os motivos, e contém a ressalva explícita de Rafael contra tratar a economia como motivo. A mensagem de 2023 é uma lembrança posterior, no contexto de uma apresentação comercial, e o próprio `LEIA-ME.md` do material alerta que "as pessoas falam de memória". A redução de custo de RDS é, portanto, registrada aqui como **consequência**, não como motivação.

## Consequências

**Positivas**
- A migration passa a rodar uma vez só, independente do número de clínicas; o deploy deixa de ter estado misto.
- Como efeito colateral, menos conexões e metadados, permitindo uma instância de RDS menor (redução de custo observada depois).

**Negativas**
- O isolamento deixa de ser físico: uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigações: testes de isolamento entre clínicas e revisão obrigatória de usos de `withoutGlobalScopes`/`DB::table`.
- O peso dos dados sensíveis em texto claro aumenta — endereçado por [ADR-012](ADR-012-criptografia-de-campo-cpf-notas.md).

## Relações

- **Supersedes** [ADR-002: Isolamento multi-tenant por um schema por clínica](ADR-002-isolamento-schema-por-clinica.md).
- **Depends on** [ADR-012: Criptografia de campo (CPF e notas clínicas)](ADR-012-criptografia-de-campo-cpf-notas.md).

## Evidências

- Commits `396964c` "feat: escopo global de tenant nos models", `e75b0d0` "feat: middleware IdentificarTenant", `08fab1a` "feat: tabelas da clínica no schema public com tenant_id", `f60eb60` "chore: comando para copiar os dados dos schemas", `f61f605` "test: isolamento entre clínicas", `827b1b7` "refactor: remove schema por clínica".
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/slack/geral.md` (2023-10-17, fonte da divergência).
