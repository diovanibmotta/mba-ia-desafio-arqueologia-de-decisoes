# ADR-009: Migração da VPS única para a AWS (RDS, ElastiCache, instâncias atrás de balanceador)

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Rafael Lima (autor do registro); demais decisores **Needs Input**
- **Relações:** relates to [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)

## Contexto

Entre 2019 e 2021 a produção rodava numa única VPS com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, com backup diário do provedor (`docs/ARQUITETURA.md`). Em 2021-06-07 Rafael registrou no #arquitetura que "a migração da VPS pra AWS terminou na sexta" (2021-06-04): RDS, ElastiCache, aplicação e worker rodando lá, com a VPS desligada em 30/06.

**Needs Input:** as fontes **não registram por que** a migração foi decidida (custo, capacidade, confiabilidade, exigência de cliente), quem a aprovou, quando foi decidida, quais alternativas foram avaliadas (outra VPS maior, outro provedor de nuvem, apenas separar o banco) nem os critérios. Também não há registro da escolha de RDS e ElastiCache em vez de Postgres/Redis em contêineres próprios. O que se sabe é o resultado, comprovado pelo código e pelo postmortem.

## Opções consideradas

**Needs Input** — nenhuma alternativa aparece nas fontes. O único indício indireto é de 2020-02-12: Rafael recusou abrir conta na AWS "só pra ter fila" e disse que, se a empresa fosse para lá, a escolha da fila seria revista (relato de [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)).

## Decisão

Mover a produção para a AWS: PostgreSQL gerenciado (RDS, uma instância), Redis gerenciado (ElastiCache) para fila, cache e sessões, aplicação Laravel em instâncias atrás de um balanceador, worker em contêiner separado, Sentry para erros. Sinais no código: `69b2887` configurou o `TrustProxies` (`$proxies = '*'`) e `LOG_CHANNEL=stderr` para rodar atrás do load balancer; `cad4e26` removeu o script de deploy da VPS; `d93c79b` deu ao scheduler contêiner próprio; `3f8c39d` criou a rota `/health`. Nota: no HEAD o `TrustProxies` voltou a `$proxies` vazio (o upgrade `40d1dc9` reverteu a linha), o que é registrado como risco no [HLD](../HLD.md).

## Consequências

**Positivas**
- Habilitou rodar mais de uma instância da aplicação atrás de um balanceador (em 2021-08-09 a segunda instância foi subida), o que expôs e levou a corrigir o estado local em disco ([ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md), [ADR-011](ADR-011-sessoes-de-usuario-no-redis.md)).
- Banco e Redis gerenciados (a conexão ao Redis passou a ser ElastiCache; o postmortem de 2022 descreve essa topologia).

**Negativas**
- O limite de conexões do RDS virou preocupação (ata de 2022-05-20, ao descartar "um banco por clínica").
- O `docs/ARQUITETURA.md` (2019) segue descrevendo a VPS, mailhog e e-mail, sem ter sido atualizado — documento desatualizado, não fonte do estado atual.
- A infraestrutura da AWS (RDS, ElastiCache, balanceador, bucket) não está versionada neste repositório; só os sinais no código e no compose (`docker-compose.yml` reproduz o ambiente local).

## Evidências

- Commits: `69b2887` (2021-05-11, configuração para rodar atrás do load balancer), `cad4e26` (2021-06-08, remove script de deploy da vps), `d93c79b` (2021-06-15, scheduler em contêiner próprio), `3f8c39d` (2021-06-22, rota de health check).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura"), `docs/ARQUITETURA.md` (seção "Infraestrutura", descrevendo o estado anterior).
- Rastros: `contexto/slack/arquitetura.md` (2021-06-07, 09:35).
- **Divergência de datas:** o primeiro sinal no código (`69b2887`, 2021-05-11) antecede o aviso de conclusão (2021-06-07). A data da ADR segue a mensagem que registra a decisão consumada.
