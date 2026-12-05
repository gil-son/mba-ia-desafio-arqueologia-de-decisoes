---
status: Accepted
date: 2021-08-10
deciders: Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
depends_on: ADR-009
---

# ADR-010: Armazenamento de anexos no S3 com URL pré-assinada

## Contexto

Com a aplicação rodando em mais de uma instância atrás do balanceador ([ADR-009](ADR-009-migracao-para-aws-load-balancer.md)), surgiu uma reclamação: um exame que a recepção subia de manhã dava 404 ao ser aberto depois, de forma intermitente (Slack #arquitetura, 2021-08-10). Causa: os anexos iam para `storage/app/anexos`, disco **local** do servidor. O upload caía numa instância e o download, na outra, que não tinha o arquivo.

Até então os anexos ficavam no disco local e o download passava pelo Laravel conferindo o login (`docs/ARQUITETURA.md`, seção "Anexos").

## Opções consideradas

`Needs Input`: as fontes não registram outras formas de armazenamento compartilhado avaliadas. O **disco local** não era uma alternativa em disputa, e sim o problema a resolver (o arquivo só existia na instância que recebeu o upload — causa dos 404 intermitentes com múltiplas instâncias). A partir daí, o Slack #arquitetura de 2021-08-10 mostra Rafael indo direto para o **S3** ("anexos vão pro S3. download por URL pré-assinada..."), sem comparar com nenhuma outra opção de armazenamento compartilhado (p. ex. um volume de rede como EFS/NFS ou outro provedor de object storage). Não há registro de quais alternativas foram descartadas nem por quê.

## Decisão

Passar a guardar os anexos no **S3**. O download deixa de passar pelo Laravel servindo o arquivo e passa a usar uma **URL pré-assinada (`temporaryUrl`)**, que expira em poucos minutos; o arquivo nunca fica público. O bucket é criado com bloqueio de acesso público e criptografia, e a aplicação recebe uma role restrita a `put`/`get`. Em desenvolvimento, o S3 é simulado por um container compatível (hoje `adobe/s3mock`). Um comando (`anexos:migrar-para-s3`) copiou os arquivos que já estavam no disco local.

## Consequências

**Positivas**
- Anexos acessíveis de qualquer instância; fim dos 404 intermitentes.
- Download seguro por URL temporária, sem expor o arquivo publicamente.

**Negativas**
- Dependência de um serviço de objetos e da geração de URLs pré-assinadas.
- Exigiu um one-off de migração dos ~41 mil arquivos existentes (comando removido depois, em `d7a7363`).

## Relações

- **Depends on** [ADR-009: Migração da VPS para a AWS com load balancer](ADR-009-migracao-para-aws-load-balancer.md) — o problema só aparece com múltiplas instâncias.

## Evidências

- Commits `72295a3` "feat: disco s3 e serviço s3 local no compose", `1eec607` "feat: anexos no s3 com url temporária", `220dd2e` "chore: comando para migrar anexos locais para o s3", `6ac7756` "fix: content-type dos anexos".
- Arquivos: `config/filesystems.php` (disco `anexos` no S3), `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `docker-compose.yml` (serviço `s3`).
- Rastro: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
