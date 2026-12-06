# ADR-011: Sessões de usuário armazenadas no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca
- **Relações:** depends on [ADR-009](ADR-009-migracao-da-vps-para-aws-gerenciada.md); relates to [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md); relates to [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)

## Contexto

Na mesma investigação do dia 2021-08-10 ([ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md)), com duas instâncias atrás do balanceador, usuários eram "deslogados do nada": a sessão ficava em arquivo (`storage/framework/sessions`), e a troca de instância perdia a sessão (confirmado por Juliana).

## Opções consideradas

1. **Sessão em arquivo local** (estado anterior) — incompatível com mais de uma instância.
2. **Sessão no Redis**, reaproveitando a conexão que já existia no ElastiCache (escolhida). Rafael: "sessão é só `SESSION_DRIVER=redis`".
3. **Needs Input:** outras alternativas (sessão em banco, afinidade de sessão no balanceador) não foram discutidas nas fontes.

## Decisão

Passar o driver de sessão para `redis`, reutilizando o Redis já existente (fila e cache, [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)). No mesmo commit, o driver padrão de cache também passou a `redis`.

## Consequências

**Positivas**
- Sessões compartilhadas entre instâncias; o relato de logout inesperado deixa de ocorrer (testado em 2021-08-18, alternando instâncias).

**Negativas**
- O Redis passa a ser dependência do login do painel, além de fila e cache: indisponibilidade dele afeta autenticação do painel (consequência derivada do código; nenhuma fonte registra incidente desse tipo).
- Sessão e fila compartilham o mesmo Redis, sem separação registrada nas fontes.

## Evidências

- Commits: `4e96d46` (2021-08-17, "sessões no redis", alterou `config/session.php`, `config/cache.php` e `.env.example`).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example` (`SESSION_DRIVER=redis`, `CACHE_DRIVER=redis`), `docs/ARQUITETURA.md` (seção "Autenticação", estado anterior em arquivo).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10, 10:46-11:13; 2021-08-18, 08:50-10:02).
