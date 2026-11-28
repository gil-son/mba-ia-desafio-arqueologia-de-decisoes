---
status: Accepted
date: 2022-05-04
deciders: Rafael Lima (CTO), Juliana Prado; orientação da DPO Paula Mendes
---

# ADR-012: Criptografia de campo (CPF e notas clínicas) com hash de CPF para busca

## Contexto

Em 2022, o time avaliava unificar as bases das clínicas num schema único ([ADR-013](ADR-013-schema-unico-tenant-id-escopo-global.md)), o que removeria a separação física que até então protegia os dados "de graça" ([ADR-002](ADR-002-isolamento-schema-por-clinica.md)). A DPO (Paula Mendes) foi consultada e respondeu por e-mail em 2022-05-03 (`contexto/emails/2022-05-03-dpo-criptografia.md`). Pontos da orientação:

1. notas clínicas (dado de saúde, sensível) e CPF precisam de **criptografia em nível de campo**, feita pela aplicação;
2. a criptografia de disco do banco gerenciado **não basta** — não protege contra acesso pela aplicação nem contra uma consulta que traga registros de outra clínica;
3. a busca por CPF, muito usada pela recepção, precisa continuar funcionando: guardar ao lado um **hash com chave** do CPF (impressão digital), que sempre dá o mesmo resultado para o mesmo número mas não permite voltar a ele;
4. unificar só **depois** de a criptografia estar em produção e os dados existentes convertidos.

Rafael aceitou a orientação por e-mail em 2022-05-04.

## Opções consideradas

- **Confiar apenas na criptografia de disco do RDS.** Descartada: não protege contra acesso pela aplicação nem contra vazamento entre clínicas por consulta.
- **Criptografia em nível de campo na aplicação, com hash com chave do CPF para busca.** Escolhida, conforme a orientação da DPO.

## Decisão

Criptografar **CPF** e **notas clínicas** em nível de campo na aplicação, usando o cast `encrypted` do Laravel. Guardar uma coluna **`cpf_hash`** (HMAC-SHA256 com chave própria, separada da chave de criptografia) para a busca por CPF, que passa a comparar o hash. Um comando converteu os dados já existentes. A chave do hash fica fora do banco (`config('app.cpf_hash_key')`).

## Consequências

**Positivas**
- Quem olha a tabela diretamente vê texto cifrado; a leitura em claro exige a chave da aplicação.
- A busca por CPF continua funcionando via `cpf_hash`, sem expor o número.
- Viabilizou a unificação do banco com proteção compatível com a LGPD ([ADR-013](ADR-013-schema-unico-tenant-id-escopo-global.md)).

**Negativas**
- Campos cifrados não são pesquisáveis diretamente nem indexáveis (daí o `cpf_hash`).
- A gestão de chaves passa a ser crítica: perder a chave inviabiliza a leitura dos dados.

## Relações

- **Relates to** [ADR-013: Unificação do multi-tenancy em schema único](ADR-013-schema-unico-tenant-id-escopo-global.md) — a criptografia foi condição prévia para a unificação.

## Evidências

- Commits `1be1d22` "feat: criptografia de cpf e notas clínicas", `98ff77d` "feat: busca de paciente por cpf com hash", `1896d92` "chore: comando para criptografar dados existentes", `0b019de` "test: criptografia de campos e busca por cpf".
- Arquivos: `app/Models/Paciente.php` (cast `cpf` encrypted + `cpf_hash` em `saving`), `app/Models/Agendamento.php` (cast `notas_clinicas` encrypted), `app/Criptografia/HashCpf.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `app/Console/Commands/CriptografarDadosPacientes.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` e `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
