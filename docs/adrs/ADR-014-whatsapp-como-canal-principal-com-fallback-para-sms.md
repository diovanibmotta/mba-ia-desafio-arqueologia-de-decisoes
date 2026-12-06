# ADR-014: WhatsApp (Cloud API da Meta) como canal principal de lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado, Helena Duarte
- **Relações:** amends [ADR-006](ADR-006-sms-via-twilio-como-canal-de-lembrete.md); depends on [ADR-005](ADR-005-interface-canal-lembrete-para-notificacoes.md)

## Contexto

Desde 2020 Helena pedia WhatsApp ("eu peço isso desde 2020"). O SMS ([ADR-006](ADR-006-sms-via-twilio-como-canal-de-lembrete.md)) funcionava, mas era caro por mensagem e o paciente o lê menos que WhatsApp (Rafael). Houve um piloto em 40 clínicas em julho e agosto de 2023: as faltas caíram de 18% para 11%. A partir de 2023-09-12 o WhatsApp virou o canal principal em todas as clínicas.

## Opções consideradas

1. **Ficar só no SMS**, que já funcionava — rejeitada: no piloto o grupo SMS ficou em 18% de faltas, contra 11% do WhatsApp; SMS é mais caro e menos lido.
2. **WhatsApp por meio de um BSP (provedor de soluções de negócios)** — a equipe olhou dois BSPs e descartou: cobram por mensagem em cima do que a Meta já cobra, e seriam mais um intermediário guardando dado de paciente (Juliana). (Nomes dos BSPs avaliados e valores: **Needs Input**, não registrados.)
3. **WhatsApp direto na Cloud API da Meta**, com template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete (escolhida): "ficou simples" (Rafael).
4. **Cadeia de canais com fallback:** WhatsApp só para paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS como antes (escolhida).

## Decisão

Implementar `WhatsAppCloud` como mais uma implementação de [`CanalLembrete`](ADR-005-interface-canal-lembrete-para-notificacoes.md) e uma `CanalComFallback` que tenta os canais na ordem configurada (`['whatsapp', 'sms']` em `config/lembretes.php`) e só falha se nenhum conseguir enviar. O aceite (`aceita_whatsapp`) fica no cadastro do paciente no painel; no app entra numa versão futura (o HEAD não expõe esse campo na API v1).

## Consequências

**Positivas**
- Queda de faltas de 18% para 11% no piloto (números de Rafael no #geral, a divulgar apenas como "nas clínicas do piloto").
- Entrou com pouca mudança no job, graças à interface de 2020.
- Sem intermediário (BSP) guardando dados de pacientes.

**Negativas**
- Dependência da Meta (aprovação de template, versão da Graph API fixada em configuração: `WHATSAPP_API_VERSION`) além do Twilio.
- O canal de e-mail deixou de ser usado: `EmailCanal` foi removido em 2023-12-05 (`5b4aca3`), três meses depois, sem discussão nas fontes. **Needs Input:** por que e se o e-mail foi retirado de propósito como parte desta decisão.
- O texto de lembrete é enviado como parâmetro único do template; não há confirmação de entrega registrada nas fontes.

## Evidências

- Commits: `174d1ba` (2023-09-05, canal de whatsapp pela cloud api), `e1dc55f` (2023-09-06, opt-in de whatsapp no cadastro do paciente), `16d93d2` (2023-09-12, whatsapp como canal principal com fallback para sms), `0e38e8f` (2023-09-19, teste do fallback), `5b4aca3` (2023-12-05, remove canal de e-mail).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12, 10:00-10:32; 2023-09-13), `contexto/slack/arquitetura.md` (2020-03-10, 10:06 e 10:22).
