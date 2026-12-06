# HLD — Horalis (estado atual, HEAD da `main`)

Retrato da arquitetura conferido no código do HEAD (commit `683762f` do repositório base, sem alteração de código). Decisões que moldaram o desenho estão nas [ADRs](adrs/README.md); os diagramas C4 estão em [`c4/`](c4/). Onde o código e as fontes divergem, isso é dito explicitamente. O `docs/ARQUITETURA.md` (2019) **não** descreve o estado atual e não foi usado como retrato do HEAD.

## 1. Objetivo técnico

O Horalis é um SaaS multiclínica de agendamento: a recepção, os profissionais e o administrador da clínica operam um painel web; o paciente usa um app mobile (fora deste repositório) por meio de uma API; e o sistema envia lembretes automáticos de consulta por WhatsApp e SMS. Objetivos técnicos que o desenho persegue:

- servir centenas de clínicas (900 ativas em fev/2025, segundo `contexto/slack/geral.md`) numa única instalação, com isolamento lógico entre elas ([ADR-013](adrs/ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md));
- proteger dados de saúde e CPF ([ADR-012](adrs/ADR-012-criptografia-de-campo-para-cpf-e-notas-clinicas.md));
- permitir várias instâncias da aplicação sem estado local ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md), [ADR-011](adrs/ADR-011-sessoes-de-usuario-no-redis.md));
- manter um contrato de API estável para versões antigas do app ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url-no-monolito.md)).

## 2. Arquitetura geral

Monólito Laravel 10 / PHP 8.2 com telas Blade renderizadas no servidor ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)) e uma API REST versionada no mesmo projeto. A mesma imagem de aplicação roda em três papéis: **app** (PHP-FPM atrás do nginx), **worker** (fila) e **scheduler**. Estado fica em PostgreSQL, Redis e S3 ([ADR-009](adrs/ADR-009-migracao-da-vps-para-aws-gerenciada.md)).

```mermaid
graph LR
    Staff["Recepção / profissional / admin"] -->|HTTPS| Nginx
    Paciente["App do paciente"] -->|HTTPS /api/v1| Nginx
    Nginx -->|FastCGI| App["app (PHP-FPM, Laravel)"]
    App --> PG[("PostgreSQL")]
    App --> Redis[("Redis: sessão, cache, fila")]
    App --> S3[("S3: anexos")]
    Scheduler["scheduler (schedule:work)"] --> Redis
    Worker["worker (queue:work)"] --> Redis
    Worker --> PG
    Worker --> WA["WhatsApp Cloud API"]
    Worker --> SMS["Twilio SMS"]
    App -.-> Sentry
    Worker -.-> Sentry
```

Containers que existem hoje (`docker-compose.yml` para desenvolvimento; em produção os equivalentes gerenciados da AWS, cuja definição não está no repositório — ver riscos): **nginx**, **app**, **worker**, **scheduler**, **postgres** (16), **redis** (7.2) e **s3** (no dev, um mock compatível com S3; em produção, o bucket S3). Não existem mais VPS única, mailhog, Meilisearch nem schemas por clínica.

## 3. Componentes

Principais componentes dentro do container da aplicação (detalhados em [`c4/horalis-c3.puml`](c4/horalis-c3.puml)):

| Componente | Local | Responsabilidade |
|------------|-------|------------------|
| Painel web (controllers + views Blade) | `app/Http/Controllers/*`, `resources/views/` | agenda, agendamentos, pacientes, profissionais, lista de espera, anexos, login |
| API v1 | `app/Http/Controllers/Api/V1/*`, `routes/api.php` | login do paciente, horários livres, agendamentos |
| Tenancy | `app/Tenancy/*`, `IdentificarTenant` | contexto da clínica, escopo global, preenchimento de `tenant_id` ([ADR-013](adrs/ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md)) |
| Agenda | `app/Agenda/Disponibilidade.php` | cálculo de horários livres, conflitos e bloqueios/feriados |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | upload ao S3 e URL temporária ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) |
| Criptografia | `app/Criptografia/HashCpf.php`, casts `encrypted` | CPF/notas cifrados e hash para busca ([ADR-012](adrs/ADR-012-criptografia-de-campo-para-cpf-e-notas-clinicas.md)) |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/*` | seleção, fila e envio por canais ([ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md), [ADR-005](adrs/ADR-005-interface-canal-lembrete-para-notificacoes.md), [ADR-006](adrs/ADR-006-sms-via-twilio-como-canal-de-lembrete.md), [ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)) |
| Eventos | `app/Events`, `app/Listeners` | `AgendamentoStatusAlterado`: registra log e marca lista de espera |
| Relatórios e manutenção | `RelatorioFaltas`, `CriptografarDadosPacientes` | comandos Artisan |

## 4. Fluxo de requisição

**Painel (web).** nginx → PHP-FPM → middleware `web` (cookies, sessão no Redis, CSRF) → `auth` → `tenant` (`IdentificarTenant` resolve a clínica do usuário logado e a guarda no `TenantContext`) → controller → models com `BelongsToTenant` (toda consulta recebe `where tenant_id = ?`) → Blade. Anexos: `GET /anexos/{id}` redireciona para URL temporária do S3 (10 min).

**API v1.** `POST /api/v1/auth/token` (e-mail, senha, slug da clínica, dispositivo) devolve token Sanctum; demais rotas usam `auth:sanctum` + `tenant` (a clínica vem do dono do token; [ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum-por-dispositivo.md)) e limite de 60 req/min por usuário ou IP.

**Lembretes (assíncrono).** `scheduler` roda `lembretes:enfileirar` a cada 10 min (`withoutOverlapping`): para cada clínica calcula "agora" no fuso dela, seleciona agendamentos `agendado`/`confirmado` sem lembrete nas próximas 24 h, usa trava de cache por agendamento e despacha `EnviarLembreteAgendamento` na fila `notificacoes` (Redis). O `worker` executa o job (30 s, 3 tentativas, backoff 30/120/300 s), que usa `CanalComFallback`: WhatsApp (se o paciente aceita) e, em falha ou sem aceite, SMS; ao fim grava `lembrete_enviado_em`.

## 5. Modelo de dados

PostgreSQL, **schema único**; toda tabela de clínica tem `tenant_id` ([ADR-013](adrs/ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md)):

- `tenants` (nome, slug, timezone) e `users` (equipe; `tenant_id`, `papel`: admin/recepcao/profissional);
- `profissionais`, `servicos`, `disponibilidades` (faixas por dia da semana), `bloqueios` (dia ou intervalo, por profissional ou clínica);
- `pacientes` (`cpf` cifrado, `cpf_hash`, telefone, e-mail, `senha` do app, `aceita_whatsapp`), único por (`tenant_id`, `email`);
- `agendamentos` (paciente, profissional, serviço, início, fim, status `agendado|confirmado|cancelado|faltou|realizado`, convênio, link de teleconsulta, `notas_clinicas` cifrada, `lembrete_enviado_em`);
- `anexos` (caminho no S3, nome, tipo, tamanho), `lista_espera` (paciente, data desejada, `avisado_em`);
- `personal_access_tokens` (Sanctum) e `failed_jobs`. Filas, cache e sessões ficam no Redis, não no banco.

## 6. Interfaces públicas

- **Painel web** (`routes/web.php`): `/login`, `/agenda`, `/agendamentos`, `/pacientes`, `/profissionais`, `/lista-espera`, `/anexos/{id}`, `/health` (JSON `{"status":"ok"}`).
- **API REST v1** (`routes/api.php`, prefixo `/api/v1`, [ADR-007](adrs/ADR-007-api-rest-versionada-na-url-no-monolito.md)): `POST /auth/token`, `GET /horarios`, `GET|POST /agendamentos` (POST aceita `reagendar_de`), `DELETE /agendamentos/{id}`. Conflito de horário devolve 409.
- **Integrações de saída:** WhatsApp Cloud API (Graph API da Meta, HTTPS), Twilio (HTTPS), S3 (SDK), Sentry (SDK).

## 7. Escalabilidade

- Camada web e worker sem estado local: sessões no Redis, arquivos no S3, trava de lembretes no cache — permitem várias instâncias atrás do balanceador ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md), [ADR-011](adrs/ADR-011-sessoes-de-usuario-no-redis.md)).
- Migrations rodam uma única vez, independentemente do número de clínicas ([ADR-013](adrs/ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md)).
- Lembretes: um job por lembrete; escala adicionando workers. A seleção percorre as clínicas em sequência no `scheduler`.
- Banco: uma instância PostgreSQL (RDS segundo o postmortem de 2022); sem réplicas de leitura nem particionamento nos fontes.
- Não há métricas de capacidade nas fontes: números de carga, dimensionamento de instâncias e limites de conexão atuais são **Needs Input**.

## 8. Segurança

- **Autenticação:** painel por e-mail/senha com sessão em Redis e CSRF; API com Sanctum, token por dispositivo ([ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum-por-dispositivo.md)).
- **Isolamento entre clínicas:** escopo global por `tenant_id` + testes de isolamento (`tests/Feature/Tenancy`) ([ADR-013](adrs/ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md)).
- **Dados sensíveis:** `cpf` e `notas_clinicas` cifrados na aplicação; busca por `cpf_hash` (HMAC-SHA256 com chave própria) ([ADR-012](adrs/ADR-012-criptografia-de-campo-para-cpf-e-notas-clinicas.md)).
- **Anexos:** bucket privado, URLs temporárias de 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)); o bloqueio de acesso público e a criptografia do bucket foram relatados no Slack, mas não são verificáveis neste repositório.
- **API:** limite de 60 req/min; validação de entrada nos controllers.

## 9. Observabilidade

- **Erros:** Sentry (`app/Exceptions/Handler.php`, `config/sentry.php`). O postmortem de 2022 registra que o Sentry detectou o incidente em 2 minutos e prevê alerta por volume de eventos (configuração fora do repositório).
- **Logs:** canal `stderr` por padrão (`LOG_CHANNEL` no `.env.example`); mudanças de status de agendamento são registradas pelo listener.
- **Saúde:** `GET /health` e healthcheck do compose; o `scheduler` e o `worker` não têm healthcheck no compose.
- **Falhas de fila:** tabela `failed_jobs`.
- Métricas, tracing e dashboards: não há nas fontes (`SENTRY_TRACES_SAMPLE_RATE=0` no exemplo).

## 10. Riscos

Observações do HLD, sem alterar código nem registrar decisões novas:

1. **`TrustProxies` sem proxies confiáveis no HEAD.** `69b2887` (2021) definiu `$proxies = '*'` para rodar atrás do load balancer; o upgrade `40d1dc9` (2023) voltou a `$proxies` vazio. Se a produção depende disso, IP do cliente (limite de API) e esquema HTTPS podem ser lidos errado. Verificar no ambiente.
2. **Escopo global falha aberto.** `TenantScope` só filtra com tenant ativo; comandos e workers rodam sem filtro e dependem de filtragem manual (`EnfileirarLembretes`, `RelatorioFaltas` filtram por `tenant_id`). `CriptografarDadosPacientes` usa `DB::table` sem filtro. A ata de 2022 exigia revisar esses usos.
3. **Divergência ata × código:** a ata previa jobs com `tenant_id` no payload; o job só carrega `agendamentoId`.
4. **Papéis sem imposição.** `users.papel` e `User::ehAdmin()` existem, mas nenhuma rota ou controller os usa: toda a equipe da clínica tem o mesmo acesso.
5. **Tokens de API sem expiração** (`config/sanctum.php`: `expiration => null`).
6. **Gestão de chaves:** a rotação de `APP_KEY` e de `CPF_HASH_KEY` não está documentada ([ADR-012](adrs/ADR-012-criptografia-de-campo-para-cpf-e-notas-clinicas.md), Needs Input).
7. **Infraestrutura fora do repositório:** RDS, ElastiCache, balanceador, bucket e deploy não estão versionados; não há pipeline no repositório (o postmortem cita uma) ([ADR-009](adrs/ADR-009-migracao-da-vps-para-aws-gerenciada.md), Needs Input).
8. **Redis é ponto único** para sessão, cache e fila; sua queda derruba login e lembretes.
9. **Banco numa instância** e seleção de lembretes sequencial por clínica: com 900 clínicas o ciclo de 10 min pode se alongar (não medido).
10. **Documentação defasada:** `docs/ARQUITETURA.md` ainda descreve VPS, schemas por clínica, e-mail e mailhog. Para o estado atual vale este HLD.
11. **Dependência de terceiros** (Meta, Twilio) sem confirmação de entrega registrada; o fallback cobre falha de envio, não entrega.

Decisões superadas, para contexto histórico apenas: [ADR-002](adrs/ADR-002-isolamento-por-schema-postgres-por-clinica.md) (schema por clínica) e [ADR-003](adrs/ADR-003-lembretes-por-email-via-comando-agendado-sincrono.md) (lembrete síncrono por cron).
