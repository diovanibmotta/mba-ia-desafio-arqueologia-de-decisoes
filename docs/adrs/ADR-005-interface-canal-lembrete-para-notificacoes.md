# ADR-005: Interface `CanalLembrete` para desacoplar o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Marcos Teixeira, com pedido de Helena Duarte ("um dia vai ter WhatsApp, deixa preparado")
- **Relações:** depends on [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)

## Contexto

Ao decidir incluir SMS ([ADR-006](ADR-006-sms-via-twilio-como-canal-de-lembrete.md)), a equipe sabia que outros canais viriam (Helena: "e um dia vai ter WhatsApp"). O job de lembrete da [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md) enviava e-mail diretamente.

## Opções consideradas

1. **O job chama o provedor de cada canal diretamente** — rejeitada por Rafael ("o job não chama o Twilio direto").
2. **Interface `CanalLembrete` com `enviar($paciente, $mensagem)`; cada canal é uma implementação** (escolhida). O e-mail passa a ser só uma implementação.
3. Escolha do canal por clínica nas configurações (sugerida por Juliana) — **adiada**: "por enquanto simples: um canal pra todo mundo, configurado no `.env`".

## Decisão

Introduzir a interface `CanalLembrete`; o job depende da interface (resolvida pelo container de serviços do Laravel), não de um provedor. Canal escolhido globalmente por configuração (`config/lembretes.php`), não por clínica.

## Consequências

**Positivas**
- Adicionar canais exige pouca mudança: o WhatsApp de 2023 entrou como "mais uma implementação" e uma cadeia com fallback, "quase sem mexer no job" (Marcos, 2023-09-12; Juliana: "a interface de 2020 se pagou").
- Existe o decorador `LogCanal` para desenvolvimento (driver `log`), útil em ambientes sem credenciais.

**Negativas**
- A escolha continua global: não há configuração por clínica no HEAD (`config/lembretes.php`).
- O canal de e-mail, primeira implementação, foi removido em 2023-12-05 (`5b4aca3`) sem discussão registrada. **Needs Input:** por que o e-mail foi removido e se a decisão foi consciente (as fontes não dizem).

## Evidências

- Commits: `850b301` (2020-03-10, "interface de canal pros lembretes"), `ecca671` (2020-03-16, config dos lembretes no env), `8e6ba6a` (2020-07-08, canal log para dev).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Providers/AppServiceProvider.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10, 10:22-10:30), `contexto/slack/geral.md` (2023-09-12, 10:05-10:06).
