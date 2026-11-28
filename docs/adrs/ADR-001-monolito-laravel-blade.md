---
status: Accepted
date: 2019-04-02
deciders: Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO)
---

# ADR-001: Monólito Laravel com telas em Blade (renderização no servidor)

## Contexto

No kickoff técnico do Horalis (ata de 2019-04-02), o time precisava entregar em **três meses** um MVP de agendamento para três clínicas parceiras, com a primeira mensalidade começando a contar em julho de 2019 — prazo tratado como inegociável pela CEO. As telas previstas eram formulários e listagens (agenda, cadastro de pacientes, marcação/cancelamento, relatório simples). O app do paciente, pagamentos e prontuário completo ficaram explicitamente fora do MVP.

A equipe de desenvolvimento era formada por duas pessoas (Rafael e Juliana), ambas com experiência consolidada em PHP e Laravel.

## Opções consideradas

- **Monólito Laravel com Blade (SSR), sem front-end separado.** Uma única base de código; cada tela é uma view Blade renderizada no servidor.
- **Back-end em Node com uma SPA em React.** Dois projetos (API + front) e uma stack que o time não dominava.

## Decisão

Construir o sistema como um **monólito em PHP/Laravel com as telas renderizadas no servidor em Blade**, sem front-end separado nem build de JavaScript.

Motivos registrados na ata:
- o time domina PHP/Laravel e já entregou projetos assim;
- com três meses de prazo, não há espaço para aprender stack nova nem manter dois projetos;
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

A alternativa Node + React foi descartada porque ninguém do time tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado. Rafael registrou que poderia ser revisto no futuro se surgisse app ou front mais rico — o que de fato ocorreu em 2021, mas sem abandonar o monólito (ver [ADR-007](ADR-007-api-rest-versionada-na-url.md)).

## Consequências

**Positivas**
- Entrega dentro do prazo do MVP, com uma stack dominada pelo time.
- Uma base única, simples de operar numa VPS pequena.
- O padrão SSR/Blade segue vigente no HEAD (painel da recepção).

**Negativas**
- O acoplamento de apresentação e domínio no monólito dificulta reaproveitar a camada de negócio por outros clientes; quando o app do paciente surgiu, foi preciso expor uma API dentro do próprio monólito ([ADR-007](ADR-007-api-rest-versionada-na-url.md)).
- Sem build de front-end, interfaces mais ricas exigiriam uma mudança de abordagem.

## Evidências

- Commit `c5c258b` "projeto inicial (laravel 5.8)" e `92b00f0` "remove frontend do skeleton, vamos de blade puro".
- Arquivos: `composer.json` (Laravel), `resources/views/` (telas Blade), `routes/web.php` (rotas do painel).
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, stack) e `docs/ARQUITETURA.md`.
