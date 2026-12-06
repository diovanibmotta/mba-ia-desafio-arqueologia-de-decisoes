# ADR-008: Autenticação da API com Laravel Sanctum, um token por dispositivo

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:** depends on [ADR-007](ADR-007-api-rest-versionada-na-url-no-monolito.md); amended by [ADR-013](ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md) (a clínica passou a ser identificada pelo dono do token, e não mais pelo header `X-Clinica`)

## Contexto

O app do paciente precisava autenticar chamadas à API ([ADR-007](ADR-007-api-rest-versionada-na-url-no-monolito.md)). Beatriz propôs JWT com `tymon/jwt-auth`, que usava em empregos anteriores. Juliana levantou o problema da revogação: se o paciente perde o celular ou a clínica bloqueia o paciente, como derrubar o token?

## Opções consideradas

1. **JWT (tymon/jwt-auth)** — descartada: stateless, difícil de revogar; contornar com blacklist em cache ou token curto com refresh seria "reinventar sessão em cima de JWT" (Rafael); e é dependência de terceiro.
2. **Laravel Sanctum, token opaco guardado no banco, um por dispositivo** (escolhida): revogar é apagar a linha; é oficial do Laravel (menos uma dependência de terceiro).

## Decisão

Autenticar a API com **Sanctum** (`auth:sanctum`), emitindo um token por dispositivo no login do paciente (`POST /api/v1/auth/token`). Na época, a tabela `personal_access_tokens` ficava no schema da clínica; o app mandava o slug da clínica no login e o header `X-Clinica`, e o middleware ajustava o `search_path` antes do Sanctum (2021-02-18).

## Consequências

**Positivas**
- Revogação simples (apagar o token) e sem dependência de terceiros.
- Em 2022 o token passou a identificar a clínica: o middleware `IdentificarTenant` usa o dono do token (`9356b12`, "tenant identificado pelo dono do token"), removendo a necessidade do header `X-Clinica` ([ADR-013](ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md)).

**Negativas**
- Tokens são consultados no banco a cada requisição autenticada.
- No HEAD, `config/sanctum.php` mantém `expiration => null` (o token não expira por padrão). A migration de 2023 acrescentou `expires_at`, mas as fontes não registram decisão sobre expiração. **Needs Input:** política de expiração de tokens desejada.

## Evidências

- Commits: `4381c6b` (2021-03-02, instala sanctum), `e75f608` (2021-03-04, login do paciente por token), `9356b12` (2022-07-12, tenant identificado pelo dono do token).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `routes/api.php`, `app/Models/Paciente.php` (trait `HasApiTokens`), `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 10:20-10:30; 2021-02-18, 15:12-15:20).
