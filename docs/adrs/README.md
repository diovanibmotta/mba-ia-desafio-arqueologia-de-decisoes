# Registro de decisões arquiteturais (ADRs) do Horalis

Decisões reconstruídas de 2019 a 2025 a partir do código, do histórico do git e dos rastros (`docs/ARQUITETURA.md`, `docs/postmortems/`, `contexto/`). Cada ADR cita hash de commit, arquivo e rastro; o que as fontes não respondem está marcado como **Needs Input**, e onde as fontes divergem a ADR diz qual adotou e por quê. Visão do sistema atual: [HLD](../HLD.md) e [C4](../c4/).

## Linha do tempo

| # | Título | Status | Data | Relações (resumo) |
|---|--------|--------|------|-------------------|
| 001 | [Monólito Laravel com telas em Blade](ADR-001-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 | base de ADR-007 |
| 002 | [Isolamento por schema PostgreSQL, um por clínica](ADR-002-isolamento-por-schema-postgres-por-clinica.md) | Superseded | 2019-04-02 | superseded by ADR-013 |
| 003 | [Lembretes por e-mail via comando agendado síncrono](ADR-003-lembretes-por-email-via-comando-agendado-sincrono.md) | Superseded | 2019-04-02 | superseded by ADR-004 |
| 004 | [Fila Redis com worker dedicado para lembretes](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md) | Accepted | 2020-02-12 | supersedes ADR-003 |
| 005 | [Interface `CanalLembrete`](ADR-005-interface-canal-lembrete-para-notificacoes.md) | Accepted | 2020-03-10 | depends on ADR-004 |
| 006 | [SMS via Twilio como canal de lembrete](ADR-006-sms-via-twilio-como-canal-de-lembrete.md) | Accepted | 2020-03-10 | depends on ADR-005; amended by ADR-014 |
| 007 | [API REST versionada na URL (`/api/v1`)](ADR-007-api-rest-versionada-na-url-no-monolito.md) | Accepted | 2021-02-17 | depends on ADR-001 |
| 008 | [Autenticação da API com Sanctum, token por dispositivo](ADR-008-autenticacao-da-api-com-sanctum-por-dispositivo.md) | Accepted | 2021-02-17 | depends on ADR-007; amended by ADR-013 |
| 009 | [Migração da VPS para a AWS gerenciada](ADR-009-migracao-da-vps-para-aws-gerenciada.md) | Accepted | 2021-06-07 | relates to ADR-004 |
| 010 | [Anexos no S3 com URL pré-assinada](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Accepted | 2021-08-10 | depends on ADR-009 |
| 011 | [Sessões de usuário no Redis](ADR-011-sessoes-de-usuario-no-redis.md) | Accepted | 2021-08-10 | depends on ADR-009 |
| 012 | [Criptografia de campo para CPF e notas clínicas](ADR-012-criptografia-de-campo-para-cpf-e-notas-clinicas.md) | Accepted | 2022-05-03 | pré-condição de ADR-013 |
| 013 | [Multi-tenancy em schema único com `tenant_id` e escopo global](ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md) | Accepted | 2022-05-20 | supersedes ADR-002; depends on ADR-012; amends ADR-008 |
| 014 | [WhatsApp como canal principal, com fallback para SMS](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md) | Accepted | 2023-09-12 | amends ADR-006; depends on ADR-005 |

Nenhuma decisão ficou como Proposed ou Rejected: as fontes só registram decisões tomadas e executadas. O experimento de busca (Meilisearch) foi avaliado e **não** virou ADR (ver abaixo).

## Grafo de relações

Setas cheias: `supersedes`, `amends` e `depends on` (a seta parte de quem declara a relação). Setas tracejadas: `relates to`.

```mermaid
graph LR
    ADR001["ADR-001 Monólito Laravel/Blade"]
    ADR002["ADR-002 Schema por clínica (Superseded)"]
    ADR003["ADR-003 Lembrete síncrono por cron (Superseded)"]
    ADR004["ADR-004 Fila Redis + worker"]
    ADR005["ADR-005 Interface CanalLembrete"]
    ADR006["ADR-006 SMS Twilio"]
    ADR007["ADR-007 API REST /api/v1"]
    ADR008["ADR-008 Sanctum"]
    ADR009["ADR-009 Migração para AWS"]
    ADR010["ADR-010 Anexos no S3"]
    ADR011["ADR-011 Sessões no Redis"]
    ADR012["ADR-012 Criptografia de campo"]
    ADR013["ADR-013 Tenant_id + escopo global"]
    ADR014["ADR-014 WhatsApp + fallback SMS"]

    ADR004 -->|supersedes| ADR003
    ADR013 -->|supersedes| ADR002
    ADR013 -->|amends| ADR008
    ADR014 -->|amends| ADR006
    ADR013 -->|depends on| ADR012
    ADR005 -->|depends on| ADR004
    ADR006 -->|depends on| ADR005
    ADR014 -->|depends on| ADR005
    ADR007 -->|depends on| ADR001
    ADR008 -->|depends on| ADR007
    ADR010 -->|depends on| ADR009
    ADR011 -->|depends on| ADR009
    ADR004 -.->|relates to| ADR009
    ADR010 -.->|relates to| ADR011
    ADR011 -.->|relates to| ADR004
```

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es — a decisão precisa ser **E**strutural (afeta a forma do sistema, não só um detalhe), **E**vidente (visível no código/histórico, sem depender de suposição) e **E**stável (sobreviveu como parte do sistema, não foi um experimento ou ajuste pontual). Falhar em qualquer um deixa o item de fora.

| Candidato | Evidência | Por que não pediu ADR |
|-----------|-----------|-----------------------|
| Busca de pacientes com Laravel Scout + Meilisearch (PoC de duas semanas) | commits `a08461f`, `0494bd3`, `8629f57`; reversões `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | Falha em **estável** e **evidente**: era um teste com prazo de duas semanas, revertido na `main` e sem vestígio no HEAD. O aprendizado (busca no banco basta com ~30 mil pacientes) é registrado aqui, não como decisão vigente. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10); `pint.json` | Falha em **estrutural**: ferramenta de formatação, trocável sem afetar a arquitetura. |
| Upgrades de framework, PHP e Postgres/Redis (Laravel 6→8→9→10, PHP 7.4→8.2, Postgres 13→16) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `ea99585`, `3962b4f`, `c83bd4a` | Falha em **estrutural**: manutenção de versão; não altera a forma do sistema (Rafael: "só dependência", API não mudou). |
| Ajuste de timeout, tentativas e backoff do job de lembrete (`$timeout=30`, `$tries=3`, `$backoff=[30,120,300]`) | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12); `app/Jobs/EnviarLembreteAgendamento.php` | Falha em **estrutural**: afinação de parâmetros de uma decisão existente ([ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)), correção de incidente. |
| Cálculo do "agora" no fuso de cada clínica (hotfix dos lembretes 3 h adiantados) | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | Falha em **estrutural**: correção de bug (comparação em UTC vs horário de Brasília). |
| Extração de `Disponibilidade` para um serviço | `e3b2252`, `8cd4f7d` | Falha em **estrutural**: refatoração interna sem rastro de discussão e sem mudar fronteiras do sistema. |
| Evento `AgendamentoStatusAlterado` com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | Falha em **estrutural** e **evidente quanto ao porquê**: mecanismo interno do Laravel, listeners síncronos que apenas registram log e marcam a lista de espera; sem rastro de decisão. |
| Remoção do canal de e-mail dos lembretes | `5b4aca3`; `app/Lembretes/Canais/` | Falha em **estrutural**: remove uma implementação de uma interface já existente ([ADR-005](ADR-005-interface-canal-lembrete-para-notificacoes.md)); motivo é **Needs Input** (sem discussão nas fontes), registrado nas ADR-005 e ADR-014. |
| Sentry para erros | `2bc64ae`, `4e03756`; `config/sentry.php` | Falha em **estrutural**: integração de biblioteca de observabilidade, substituível sem mudar a arquitetura; sem rastro de decisão. |
| Scheduler em contêiner próprio e rota `/health` | `d93c79b`, `3f8c39d`; `docker-compose.yml` | Falha em **estrutural**: consequência operacional da migração para AWS ([ADR-009](ADR-009-migracao-da-vps-para-aws-gerenciada.md)). |
| Janela de deploy fora do horário comercial e congelamentos de sexta/fim de ano | `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27) | Falha em **estrutural**: regra de processo de entrega, não de arquitetura. |
| API GraphQL, app em React Native e microsserviço da agenda ("Próximos passos" de 2019) | `docs/ARQUITETURA.md` (seção "Próximos passos") | Falha em **evidente** e **estável**: intenções jamais implementadas (o código tem API REST, [ADR-007](ADR-007-api-rest-versionada-na-url-no-monolito.md), e a agenda continua no monólito). Não são decisões. |
| Funcionalidades: teleconsulta, convênio, lista de espera, relatório de faltas | `e28ebbc`, `bc6e413`, `7af58ab`, `da7e7f6` | Falha em **estrutural**: evolução de produto sobre a arquitetura existente. |
