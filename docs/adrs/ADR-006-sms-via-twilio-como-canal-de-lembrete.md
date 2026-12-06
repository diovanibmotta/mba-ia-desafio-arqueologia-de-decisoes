# ADR-006: SMS via Twilio como canal de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Marcos Teixeira, Helena Duarte
- **Relações:** depends on [ADR-005](ADR-005-interface-canal-lembrete-para-notificacoes.md); amended by [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)

## Contexto

Em março de 2020 Helena conversou com seis clínicas e todas diziam que "paciente não lê e-mail"; a Odonto Vila Mariana mediu 22% de faltas em fevereiro. As clínicas pediam SMS e, muitas, WhatsApp. Juliana avaliou que o WhatsApp oficial "hoje é bem burocrático" e que SMS "dá pra fazer rápido".

## Opções consideradas

1. **Continuar só com e-mail e melhorar texto/horário** (24 h antes e de novo 2 h antes, proposta de Marcos) — rejeitada: Helena e Rafael entenderam que o problema era o paciente não abrir e-mail, não o horário.
2. **WhatsApp** — adiado por burocracia na época (entraria em 2023, [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)).
3. **SMS por provedor externo — Twilio** (escolhida): "API simples e tem número brasileiro" (Rafael).
4. **Needs Input:** outros provedores de SMS. A fonte diz apenas que Rafael "olhou o Twilio"; não registra comparação com outros provedores nem critérios de custo (Marcos cita "uns centavos" por SMS e uma planilha que não foi preservada).

## Decisão

Adicionar o SMS como segunda implementação de [`CanalLembrete`](ADR-005-interface-canal-lembrete-para-notificacoes.md), usando a API HTTP do Twilio (`SmsTwilio`), com credenciais por variável de ambiente. Entrou em produção em 2020-03-16 primeiro nas três clínicas parceiras e o restante na semana seguinte.

## Consequências

**Positivas**
- Atende ao pedido das clínicas e é a base do mecanismo de fallback usado depois (SMS é o canal de contingência da [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)).

**Negativas**
- Custo por mensagem e dependência de provedor externo. Em março de 2024 a instabilidade do Twilio (timeouts) provocou jobs presos e SMS repetidos, o que levou ao ajuste de timeout/tries/backoff do job (`83763e2`; ver candidatos descartados no [README](README.md)).
- Telefone sem DDD gerou erro em setembro de 2020 (`13eb367`), corrigido em `13eb367`, que criou a normalização E.164 em `app/Lembretes/Telefone.php`.

## Evidências

- Commits: `8aad430` (2020-03-12, canal de sms (twilio)), `ecca671` (2020-03-16, config dos lembretes no env), `4c4d6a8` (2020-05-06, testes dos canais).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `app/Lembretes/Telefone.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10, 10:02-10:31; 2020-03-16 11:45; 2024-03-12).
