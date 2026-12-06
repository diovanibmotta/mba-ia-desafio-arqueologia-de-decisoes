# ADR-002: Isolamento dos dados por schema PostgreSQL, um por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado (com orientação do advogado da empresa, Dr. Otávio)
- **Relações:** superseded by [ADR-013](ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md)

## Contexto

O sistema guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. Na kickoff, Helena trouxe a orientação do advogado da empresa: isolar os dados de cada clínica "da forma mais forte que for viável", para que um erro de programação não exponha pacientes de uma clínica a outra. O banco escolhido era PostgreSQL (o Rafael já o havia deixado configurado).

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`) no mesmo banco, com as mesmas tabelas em cada um (escolhida).
2. **Banco único com coluna `clinica_id` em cada tabela**, filtrando nas consultas — descartada pelo risco de vazamento: basta uma consulta sem o filtro para mostrar dados de outra clínica.

(Um banco por clínica e Row Level Security só foram avaliados em 2022, na reunião de [ADR-013](ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md); não aparecem nas fontes de 2019.)

## Decisão

Cada clínica ganha um schema próprio `clinica_<slug>`; o schema `public` guarda só o que é comum (`tenants` e `users`). A aplicação identifica a clínica pelo usuário logado e aponta a conexão para o schema certo em cada requisição (middleware que troca o `search_path`). Migrations das tabelas da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`; clínica nova nasce com `tenants:criar`. Rafael ficou responsável por essas peças.

## Consequências

**Positivas**
- Uma consulta esquecida sem filtro não enxerga outra clínica: o isolamento é físico, não depende de disciplina de código (motivo registrado em ata e em `docs/ARQUITETURA.md`).

**Negativas**
- Toda migration precisa rodar em N schemas; o tempo cresce com o número de clínicas. Em 12/04/2022, com 380 schemas e ~50 s por schema, a release 2.14 levou cerca de 5h30 para migrar e deixou clínicas com erro 500 durante o estado misto (`docs/postmortems/2022-04-12-deploy-travado.md`). Esse incidente motivou a revisão que resultou em [ADR-013](ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md), que **substituiu** esta decisão em junho de 2022.
- Migrações novas precisavam ir para a pasta `tenant`; caso contrário a tabela era criada só no `public` (alerta em `docs/ARQUITETURA.md`).
- O token da API (Sanctum) vivia no schema da clínica, exigindo que o app enviasse o slug no login e o header `X-Clinica` ([ADR-008](ADR-008-autenticacao-da-api-com-sanctum-por-dispositivo.md)).

## Evidências

- Commits: `7a4da6a` (2019-05-08, "schema por clinica: migrations da clinica separadas e search_path no middleware"), `797ec44` (2019-05-10, `tenants:migrate`), `47031f4` (2019-05-17, `tenants:criar`). Remoção da implementação: `827b1b7` (2022-06-28).
- Arquivos: `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas"), `database/migrations/2019_05_06_140000_create_tenants_table.php` (coluna `schema`, removida depois), `app/Http/Middleware/DefinirSchemaTenant.php` (existiu entre 2019 e 2022, ver `7a4da6a`).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3), `contexto/slack/arquitetura.md` (2019-05-14: middleware setando o `search_path` e `tenants:migrate` rodando), `docs/postmortems/2022-04-12-deploy-travado.md`.
