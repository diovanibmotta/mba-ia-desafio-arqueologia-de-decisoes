# Horalis — arqueologia de decisões

Reconstrução, a partir do código, do histórico do git e de rastros incompletos, das decisões arquiteturais do Horalis (2019–2025) e do retrato da arquitetura de hoje. Enunciado original do desafio: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

## Onde está cada parte (ordem de leitura sugerida)

1. **Este README** — como o trabalho foi conduzido.
2. [`docs/adrs/README.md`](docs/adrs/README.md) — índice: linha do tempo, grafo Mermaid de relações e candidatos avaliados que **não** viraram ADR (regra dos 3 Es).
3. [`docs/adrs/ADR-001…ADR-014`](docs/adrs/) — 14 ADRs em MADR (português), com status, data, relações, evidências (commit + arquivo + rastro), **Needs Input** onde as fontes calam e divergências registradas onde discordam.
4. [`docs/HLD.md`](docs/HLD.md) — HLD do HEAD, com links para as ADRs vigentes e riscos.
5. [`docs/c4/`](docs/c4/) — C4 níveis 1, 2 e 3 em PlantUML (`horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml`).

## Ferramentas de IA e papel de cada uma

- **Claude Code (modelo Sonnet 5.5)** — único assistente usado, rodando na máquina com acesso ao terminal: ler o `git log`/`git show`, ler os rastros e o código, rascunhar ADRs, HLD e C4, e verificar mecanicamente hashes, caminhos e compilação.
- Não usei os plugins do professor (gerador de ADR/C4): o gerador de ADR sai do formato pedido (status traduzidos, data, sem commits) e o de C4 parte de um FDD que não existe aqui. O formato MADR do enunciado foi escrito direto.
- **PlantUML** (`plantuml.jar` da release oficial, baixado fora do repositório) apenas para o `-checkonly`.
- O papel da IA foi redigir e conferir; as escolhas de recorte (o que é decisão, o que fica de fora, o que é Needs Input) e a aceitação de cada afirmação foram revisadas contra as fontes.

## Como organizei o trabalho

1. **Fork e clone completo** (163 commits; histórico intacto, só commits novos por cima).
2. **Rastros primeiro**, na ordem: `contexto/LEIA-ME.md` (avisos de que o material é incompleto), ata de 2019 (stack e schema por clínica), `docs/ARQUITETURA.md` (2019), os dois canais do Slack (#arquitetura e #geral), o postmortem de 2022, o e-mail da DPO e a ata de multi-tenancy. Para cada decisão anotei data, quem decidiu, motivos, alternativas e o que ficou sem resposta.
3. **Histórico do git**: li o `git log` inteiro (163 commits) para fixar datas e achar o que os rastros não cobrem (por exemplo a remoção do canal de e-mail e o experimento Meilisearch com seus três reverts).
4. **Código do HEAD**: conferi cada afirmação contra o código atual (rotas, middleware, tenancy, canais, compose, config), pois `ARQUITETURA.md` descreve o sistema de 2019.
5. **Lista de candidatos** → regra dos 3 Es → 14 ADRs (cada uma uma única decisão) e uma tabela de itens descartados. Decisões irmãs do mesmo dia (S3 e sessões; interface de canal e SMS; REST e Sanctum) viraram ADRs separadas para não juntar duas decisões.
6. **Relações**: supersessão (002→013, 003→004), emendas (013 emenda 008; 014 emenda 006), dependências; o grafo do índice espelha exatamente os metadados.
7. **HLD** a partir do código; **C4** a partir do HLD (os três no mesmo sistema de hoje); `-checkonly` rodado assim que os três arquivos existiram.
8. **Verificação mecânica** antes de publicar: `git cat-file -e` em todo hash citado, `git log main -- <caminho>` em todo caminho, `git diff --stat` do último commit do base contra a `main` fora das pastas permitidas, `plantuml -checkonly`.

## Prompts (adaptados do que usei)

Extração dos rastros, forçando separar o provado do plausível:

```text
Leia o arquivo contexto/atas/2022-05-20-reuniao-tenancy.md. Para cada decisão, devolva uma tabela:
decisão | quem decidiu | data | motivo (citação literal) | alternativas citadas e por que caíram | o que o texto NÃO responde.
Não complete lacunas. Se o motivo não está escrito, escreva "NÃO RESPONDE" e diga o que precisaria ser perguntado.
Quando duas fontes discordarem, liste as duas frases lado a lado.
```

Verificação de evidência antes de aceitar um rascunho:

```text
Para cada hash e caminho citado em docs/adrs/ADR-0XX-*.md, rode git show --stat <hash> e git log main --oneline -- <caminho>.
Diga, por item: o commit existe? a data bate com a que a ADR afirma? o que o diff realmente muda?
Aponte qualquer frase da ADR cujo "porquê" não esteja em nenhum rastro e marque como Needs Input.
```

## Erros da IA que peguei

1. **Hash trocado (pego antes de gravar).** Ao montar as evidências do login por token da API ([ADR-008](docs/adrs/ADR-008-autenticacao-da-api-com-sanctum-por-dispositivo.md)), a IA citou `e75b0d0` — que é o commit do middleware `IdentificarTenant` de 2022-06-08. O login do paciente é `e75f608` (2021-03-04). Denunciou o erro a conferência de hash × título no `git log`; corrigi para `e75f608` e mantive `e75b0d0` só na [ADR-013](docs/adrs/ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md). Daí a regra: nenhum hash vai para ADR sem `git cat-file -e` e leitura do título/diff.
2. **Motivo inventado na migração para a AWS.** O primeiro rascunho da [ADR-009](docs/adrs/ADR-009-migracao-da-vps-para-aws-gerenciada.md) apresentava o disco a 85% e o Postgres apertado na VPS (falas de 2020) como contexto da migração. Nenhuma fonte liga esses fatos à migração; foi um palpite plausível. Removi e marquei **Needs Input** para motivo, alternativas e decisores.
3. **Proxy confiável "da AWS" que não existe mais.** O rascunho da ADR-009 dizia que o `TrustProxies` passou a aceitar os cabeçalhos da AWS ELB em `69b2887`. O `git show` mostrou que `69b2887` só definiu `$proxies = '*'` (a lista de headers já existia desde 2021-01); e `git log -- app/Http/Middleware/TrustProxies.php` mostrou que o upgrade `40d1dc9` (2023) desfez a linha. Corrigi o texto e levei o fato ao HLD como risco, em vez de descrever o balanceador como configurado.
4. **Relações inconsistentes entre ADRs.** Os rascunhos declaravam `relates to` de um lado e `depends on` do outro para o mesmo par (ex.: ADR-005 × ADR-006, ADR-007 × ADR-008, ADR-009 × ADR-010/011). Percebi ao montar o grafo Mermaid do índice, que exige que cada seta exista nos metadados e vice-versa; padronizei para uma única relação por par e conferi os 14 arquivos.
5. **Armadilha do documento de 2019 (fonte desatualizada, não erro da IA).** `docs/ARQUITETURA.md` descreve VPS, e-mail, mailhog, schema por clínica e "API GraphQL"; nada disso é o estado atual. O HLD parte do código, e o GraphQL foi tratado como intenção nunca implementada ([ADR-007](docs/adrs/ADR-007-api-rest-versionada-na-url-no-monolito.md)).

Observação sobre o motivo da unificação do banco: a divergência entre a ata de 2022 (motivo = deploy) e a fala de 2023 no #geral (motivo = economia no RDS) foi identificada na leitura das fontes e registrada na [ADR-013](docs/adrs/ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md), com a ata adotada.

## O que não consegui provar

Infraestrutura (RDS, ElastiCache, balanceador, bucket, pipeline) não está no repositório; as ADRs que dependem disso dizem o que é relato do Slack e o que é visto no código. O experimento Meilisearch ficou fora das ADRs por não ser estável nem evidente no HEAD.
