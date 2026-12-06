# ADR-013: Multi-tenancy em schema único, com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira (reunião de 2022-05-20)
- **Relações:** supersedes [ADR-002](ADR-002-isolamento-por-schema-postgres-por-clinica.md); depends on [ADR-012](ADR-012-criptografia-de-campo-para-cpf-e-notas-clinicas.md); amends [ADR-008](ADR-008-autenticacao-da-api-com-sanctum-por-dispositivo.md)

## Contexto

O postmortem de 2022-04-12 mostrou que `tenants:migrate` demorou ~5h30 para passar por 380 schemas e deixou clínicas em erro 500 durante o estado misto (código novo, schema antigo). Uma de suas ações era "Avaliar o modelo de multi-tenancy". A reunião de 2022-05-20 fixou dois problemas a resolver: (1) o tempo de migration cresce com o número de clínicas (previsão comercial de passar de 600 até o fim de 2023); (2) o deploy tem estado misto.

## Opções consideradas

1. **Manter schema por clínica, migrando em paralelo** — protótipo de Juliana reduziria 5h30 para ~50 min com 8 processos. Descartada: só reduz o tempo, não muda a natureza do problema; estado misto continua; paralelismo limitado pela carga do banco (índices em tabelas grandes em paralelo podem derrubar o desempenho).
2. **Um banco por clínica** — descartada: piora a migração (380 bancos) e a gestão de conexões, e o limite de conexões do RDS já preocupava.
3. **Schema único com Row Level Security** — descartada: conflita com o pool de conexões (variável de sessão pode ser herdada por outra requisição, vazando dados), e ninguém do time dominava RLS. Rafael registrou que a ideia pode ser revisitada.
4. **Schema único com coluna `tenant_id` e escopo global na aplicação** (escolhida).

## Decisão

Todas as tabelas de clínica ganham `tenant_id`. Uma trait `BelongsToTenant` aplica um escopo global (`TenantScope`) que filtra por `tenant_id` e preenche o campo na criação; o middleware `IdentificarTenant` guarda a clínica da requisição (do usuário logado ou, na API, do dono do token) num `TenantContext`; `tenants:migrate` deixa de existir e volta o `php artisan migrate` comum. Os dados foram copiados dos schemas `clinica_<slug>` para o schema único por comando, com verificação de contagem por tabela, numa janela de sábado (concluída antes de 2022-06-27) e o schema por clínica foi removido em 2022-06-28.

**Condição:** a unificação só começou depois de a criptografia da [ADR-012](ADR-012-criptografia-de-campo-para-cpf-e-notas-clinicas.md) estar em produção.

**Motivo (divergência entre fontes).** A ata de 2022-05-20 diz que o motivo foi o deploy (migration única, sem estado misto) e registra: o efeito colateral de reduzir conexões e talvez permitir um RDS menor "não foi motivo da escolha", Rafael pediu para "não vender a mudança como economia". Já em 2023-10-17 (`contexto/slack/geral.md`), Helena afirmou que "a unificação do banco foi pra economizar no RDS" e Thiago respondeu que "a conta caiu bastante depois disso". **Fonte adotada: a ata de 2022-05-20**, por ser contemporânea, escrita pelos participantes da decisão, explícita sobre o que foi e o que não foi motivo, e coerente com o postmortem e o código; a fala de 2023 é de memória, 17 meses depois, de quem não participou da reunião, e Thiago só confirma o efeito (custo menor), não o motivo.

## Consequências

**Positivas**
- A migration roda uma vez, independentemente do número de clínicas; o deploy deixa de ter estado misto. Efeito colateral registrado: menos conexões e metadados, queda do custo de infraestrutura (não era o motivo).
- A API passou a identificar a clínica pelo dono do token (`9356b12`), sem `X-Clinica` ([ADR-008](ADR-008-autenticacao-da-api-com-sanctum-por-dispositivo.md)).

**Negativas**
- Perde-se a separação física: um escape do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode expor outra clínica. Mitigações da ata: testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`), revisão obrigatória de `withoutGlobalScopes` e `DB::table`, e criptografia de campos ([ADR-012](ADR-012-criptografia-de-campo-para-cpf-e-notas-clinicas.md)).
- No HEAD o `TenantScope` só filtra quando há tenant ativo (`TenantContext::ativo()`): sem contexto ativo (comandos, workers) as consultas não são filtradas e cada código precisa filtrar por `tenant_id` explicitamente (como faz `EnfileirarLembretes`).
- **Divergência código x ata:** a ata previa que "os jobs carregam o `tenant_id` no payload"; no HEAD o job `EnviarLembreteAgendamento` carrega só `agendamentoId`. Registrado como observação, sem corrigir.
- **Needs Input:** o resultado do ensaio em cópia de produção (tempo medido), o plano de volta da janela e a atualização do RIPD pela DPO não estão nas fontes. O `docs/ARQUITETURA.md` não foi atualizado e ainda descreve schemas por clínica.

## Evidências

- Commits: `396964c` (2022-06-07, escopo global de tenant nos models), `e75b0d0` (2022-06-08, middleware IdentificarTenant), `08fab1a` (2022-06-09, tabelas da clínica no schema public com tenant_id), `f60eb60` (2022-06-14, comando para copiar os dados dos schemas), `f61f605` (2022-06-21, teste de isolamento entre clínicas), `827b1b7` (2022-06-28, remove schema por clínica), `9356b12` (2022-07-12, tenant pelo dono do token), `d7a7363` (2022-08-09, remove comandos já executados).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/slack/arquitetura.md` (2022-06-27, 09:10), `contexto/slack/geral.md` (2023-10-17, 15:00-15:05).
