# ADR-007: API REST versionada na URL (`/api/v1`) dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, com participação de Marcos Teixeira e Juliana Prado
- **Relações:** depends on [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Em fevereiro de 2021 Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver agendamentos e cancelar. Até então tudo era Blade ([ADR-001](ADR-001-monolito-laravel-com-blade.md)). Beatriz apontou que app de loja não permite forçar atualização: "tem paciente que vai ficar meses com a versão velha instalada", portanto o contrato não pode quebrar.

## Opções consideradas

1. **API no mesmo monólito** (`routes/api.php`) — escolhida; Rafael: "a api mora no mesmo monolito".
2. **Versionar por header** — apontada por Marcos como "mais correto"; descartada: a versão na URL é mais fácil de enxergar no log e de rotear, e no app é só a base URL.
3. **Versionar na URL (`/api/v1/...`)** (escolhida): se o contrato mudar muito, nasce `/api/v2` e a v1 segue viva até os usuários atualizarem.
4. **GraphQL** — aparece apenas em `docs/ARQUITETURA.md` (2019, "Próximos passos": "App do paciente em React Native, consumindo uma API GraphQL"). **Divergência entre fontes:** o documento de 2019 previa GraphQL; a conversa de 2021 e o código adotaram REST. A ADR adota o Slack e o código, por serem posteriores, contemporâneos à decisão e confirmados por `routes/api.php`; o documento de 2019 descreve uma intenção que nunca foi implementada. **Needs Input:** por que o GraphQL foi abandonado — as fontes não registram essa discussão.

## Decisão

API **REST** em `/api/v1`, dentro do monólito, com a versão no caminho da URL. Quebras de contrato criam uma nova versão (v2) mantendo a v1.

## Consequências

**Positivas**
- Uma só base de código e deploy; reaproveitamento de models e regras (ex.: `Disponibilidade`).
- Compatibilidade preservada: em 2023-08-01 Beatriz registrou que o app 3.0 continuava usando `/api/v1`, "não precisou de v2".

**Negativas**
- Painel e API compartilham processo e escala. O incidente de 2022-04-12 afetou o painel e `GET /api/v1/agendamentos` ao mesmo tempo (`docs/postmortems/2022-04-12-deploy-travado.md`).
- A v1 precisa ser mantida indefinidamente enquanto houver versões antigas do app em uso.

## Evidências

- Commits: `c1f87bc` (2021-03-09, horários livres do profissional), `5d1b376` (2021-03-11, agendamentos do paciente), `b267361` (2021-03-17, cancelamento pelo app), `4f09b9c` (2021-03-23, testes da v1), `7be0a67` (2021-04-06, 409 quando o horário foi ocupado).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `docs/ARQUITETURA.md` (seção "Próximos passos").
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 10:00-10:30; 2023-08-01).
