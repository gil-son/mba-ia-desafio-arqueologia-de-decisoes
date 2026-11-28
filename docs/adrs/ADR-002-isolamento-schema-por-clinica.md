---
status: Superseded
date: 2019-04-02
deciders: Rafael Lima (CTO), Helena Duarte (CEO)
superseded_by: ADR-013
---

# ADR-002: Isolamento multi-tenant por um schema por clínica

## Contexto

O Horalis guarda dados de saúde de pacientes, tratados pela LGPD como dados sensíveis. No kickoff (ata de 2019-04-02), a CEO trouxe a orientação do advogado da empresa (Dr. Otávio): como o sistema guardaria dados de saúde, os dados de cada clínica deveriam ficar isolados uns dos outros "da forma mais forte que for viável", para que um erro de programação não exponha pacientes de uma clínica a outra.

## Opções consideradas

- **Um schema por clínica** (`clinica_<slug>`), cada um com as mesmas tabelas; a aplicação aponta para o schema certo em cada requisição a partir do usuário logado.
- **Banco único com uma coluna `clinica_id`** em cada tabela, filtrando por ela nas consultas.

## Decisão

Isolar cada clínica em **seu próprio schema PostgreSQL** (`clinica_<slug>`). O schema `public` guarda o que é comum (tabelas `tenants` e `users`); cada clínica ganha um schema próprio com as tabelas do dia a dia. O middleware identifica a clínica do usuário logado e troca o `search_path` da conexão para `clinica_<slug>, public`.

A alternativa de banco único com `clinica_id` foi descartada pelo risco de vazamento entre clínicas: bastaria uma consulta sem o filtro para expor dados de outra clínica. Com schemas separados, uma consulta esquecida simplesmente não enxerga outra clínica.

## Consequências

**Positivas**
- Isolamento "de graça" no nível do banco: o filtro por clínica não depende de disciplina em cada consulta.
- Atende à orientação jurídica sobre dados sensíveis.

**Negativas**
- Toda migration de tabela de clínica precisa rodar em todos os schemas (`php artisan tenants:migrate`), e o tempo total cresce com o número de clínicas.
- O deploy com migration de tenant cria um estado misto (parte das clínicas migrada, parte não). Em 2022, com 380 clínicas, isso causou um incidente de 5h30 (ver `docs/postmortems/2022-04-12-deploy-travado.md`), que levou à substituição deste modelo por [ADR-013](ADR-013-schema-unico-tenant-id-escopo-global.md).

## Relações

- **Superseded by** [ADR-013: Unificação do multi-tenancy em schema único com `tenant_id`](ADR-013-schema-unico-tenant-id-escopo-global.md).

## Evidências

- Commits `3b304c1` "wip tenancy", `7a4da6a` "schema por clinica: migrations da clinica separadas e search_path no middleware", `797ec44` "comando tenants:migrate", `47031f4` "comando pra criar clinica nova (tenants:criar)".
- Arquivos (no histórico, removidos em `827b1b7`): `app/Http/Middleware/DefinirSchemaTenant.php`, `database/migrations/tenant/`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3) e `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas").
