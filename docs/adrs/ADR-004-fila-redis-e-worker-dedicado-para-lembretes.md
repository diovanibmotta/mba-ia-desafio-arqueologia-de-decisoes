# ADR-004: Fila Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:** supersedes [ADR-003](ADR-003-lembretes-por-email-via-comando-agendado-sincrono.md); relates to [ADR-009](ADR-009-migracao-da-vps-para-aws-gerenciada.md) (em 2022 o Redis já era o ElastiCache gerenciado)

## Contexto

Em 11/02/2020 a Clínica Movimento reclamou de lembretes duplicados ou triplicados. O `lembretes:enviar` rodava em 14 min (eram 20 s com três clínicas), o cron o disparava a cada 10 min e duas execuções pegavam os mesmos agendamentos. O envio era síncrono, uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde ([ADR-003](ADR-003-lembretes-por-email-via-comando-agendado-sincrono.md)).

## Opções consideradas

1. **Apenas `withoutOverlapping()` no schedule** — proposto como paliativo; rejeitado como solução única porque a execução seguinte só pula e os lembretes atrasam (resolve a duplicação, não o tempo). Acabou adotado **junto** com a fila.
2. **Fila com driver `database`** — o mais fácil (só a tabela `jobs`), mas Rafael não quis: o worker faria polling e lock na tabela o tempo todo, pesando no Postgres que já ficava apertado na VPS à tarde; havia ainda a dúvida de em qual schema a tabela ficaria.
3. **Fila SQS** — descartada: a empresa não estava na AWS ("não vou abrir conta na AWS só pra ter fila; se um dia a gente for pra lá a gente revê").
4. **Fila Redis com worker em contêiner dedicado** (escolhida).

## Decisão

Tirar o envio de dentro do comando: `lembretes:enfileirar` apenas seleciona o que precisa sair e despacha **um job por lembrete** (`EnviarLembreteAgendamento`) na fila `notificacoes` (separada da `default` porque "vai ter outras coisas lá"), processado por um contêiner `worker` com supervisor. Uma trava no cache por agendamento evita despachar o mesmo lembrete duas vezes se o worker atrasar. O `withoutOverlapping` entra junto no schedule.

## Consequências

**Positivas**
- O comando que seleciona leva ~3 s (era minutos) e o relato de duplicados cessou no dia seguinte ao deploy (2020-02-18).
- O Redis, trazido por esta decisão, foi reaproveitado depois para sessões ([ADR-011](ADR-011-sessoes-de-usuario-no-redis.md)) e cache.

**Negativas**
- Novo componente de infraestrutura (Redis) e novo processo (worker) para operar. Falhas de envio passam a depender de política de retry: em março de 2024 a combinação timeout do job/timeout do worker/`retry_after` causou jobs presos e SMS repetidos, corrigida com ajuste de parâmetros (tratado como manutenção, não como nova decisão — ver [README](README.md)).
- No incidente de 12/04/2022 os jobs que falharam permaneceram no Redis e puderam ser reprocessados (`docs/postmortems/2022-04-12-deploy-travado.md`).

## Evidências

- Commits: `e4cf1d5` (2020-02-12, redis e worker no docker-compose), `2fb26b9` (2020-02-13, job de envio do lembrete), `d79772d` (2020-02-17, `lembretes:enviar` vira `lembretes:enfileirar`), `8142e75` (2020-02-27, evita lembrete duplicado na fila).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml` (serviços `worker` e `redis`).
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18).
