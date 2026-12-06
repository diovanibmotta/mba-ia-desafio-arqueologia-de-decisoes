# ADR-001: Monólito Laravel com telas renderizadas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte (CEO), Rafael Lima (CTO), Juliana Prado (desenvolvedora)
- **Relações:** — (a API do app nasceu dentro deste monólito; relação declarada na ADR-007)

## Contexto

O Horalis nasceu como um MVP de três meses para três clínicas parceiras, com entrada em produção prevista para o começo de julho de 2019 (prazo "inegociável", pois a primeira mensalidade das parceiras começava a contar em julho). O escopo do MVP eram formulários e listagens: agenda por profissional, cadastro de pacientes, marcação/remarcação/cancelamento pela recepção e lembrete por e-mail. O app do paciente ficou explicitamente fora do MVP. O time era de duas pessoas (Rafael e Juliana), ambas com experiência em PHP/Laravel.

## Opções consideradas

1. **Monólito PHP/Laravel com views Blade renderizadas no servidor, sem front-end separado** (escolhida).
2. **Back-end em Node com SPA em React** — descartada na kickoff: ninguém do time tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado nem a manutenção de dois projetos (API + front).

## Decisão

Construir o Horalis como um **monólito Laravel com telas server-side em Blade**, sem front-end separado e sem build de JavaScript. O visual vem de um CSS simples (`public/css/painel.css`). Rafael registrou que a decisão poderia ser revista "se houver app ou front mais rico", mas não no MVP.

Motivos registrados na ata: (i) o time domina PHP/Laravel; (ii) o prazo de três meses não deixa espaço para stack nova nem para dois projetos; (iii) as telas do MVP não exigem interface dinâmica.

## Consequências

**Positivas**
- Entrega do MVP no prazo, com uma única base de código e um único deploy.
- Base reaproveitada depois: a API do app do paciente foi acrescentada no mesmo projeto ([ADR-007](ADR-007-api-rest-versionada-na-url-no-monolito.md)), e o painel segue em Blade até o HEAD (`routes/web.php`, `resources/views/`).

**Negativas**
- Painel e API compartilham o mesmo processo, deploy e banco; qualquer escala da API escala também o painel.
- Interface menos dinâmica (sem SPA). A ata deixou a revisão da decisão em aberto para quando houver front mais rico; as fontes não registram nenhuma revisão posterior.

## Evidências

- Commits: `c5c258b` (2019-04-01, projeto inicial Laravel 5.8) e `92b00f0` (2019-04-01, "remove frontend do skeleton, vamos de blade puro").
- Arquivos: `composer.json`, `routes/web.php`, `resources/views/layouts/painel.blade.php`, `docs/ARQUITETURA.md` (seção "Visão geral").
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Stack e forma de construir o sistema").

**Observação de cronologia:** os dois commits de criação do projeto (2019-04-01) antecedem em um dia a reunião de kickoff que registra a decisão (2019-04-02); a ata, contudo, lista "criar repositório, projeto Laravel e ambiente" como próximo passo. A data da ADR segue a ata, que é o rastro que registra o porquê. O framework evoluiu por upgrades (Laravel 5.8 → 10, PHP 8.2 no HEAD), tratados como manutenção e não como decisão (ver lista de candidatos descartados em [README](README.md)).
