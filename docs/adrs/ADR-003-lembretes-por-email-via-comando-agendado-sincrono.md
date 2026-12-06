# ADR-003: Lembretes por e-mail enviados por comando agendado, de forma síncrona

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima, Juliana Prado
- **Relações:** superseded by [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)

## Contexto

O escopo do MVP incluía lembrete do atendimento ao paciente por e-mail. Na kickoff ficou definido que o envio sairia de "comando agendado no cron (detalhes com a Juliana)", usando o SMTP do provedor da VPS "por enquanto". Em 2019 eram três clínicas parceiras.

## Opções consideradas

- **Comando Artisan agendado (cron + `schedule:run`) que busca os agendamentos e envia o e-mail na hora, via SMTP** (escolhida).
- **Needs Input:** as fontes não registram nenhuma alternativa avaliada em 2019 (por exemplo envio assíncrono por fila). A única justificativa para o envio síncrono é a fala de Rafael em 2019-06-03: "por enquanto síncrono mesmo, são 3 clínicas".

## Decisão

Um comando `lembretes:enviar`, agendado no `app/Console/Kernel.php` a cada 10 minutos (cron do servidor chama `schedule:run` a cada minuto), percorre as clínicas, busca agendamentos das próximas 24 h sem lembrete, envia o e-mail sincronamente por SMTP e grava `lembrete_enviado_em`.

## Consequências

**Positivas**
- Implementação simples, sem infraestrutura nova: entregou o requisito do MVP no prazo.

**Negativas**
- O tempo de execução crescia com o número de clínicas e com a latência do SMTP (uma conexão por e-mail). Em fevereiro de 2020 o comando levou 14 min; como o cron o chamava a cada 10 min, duas execuções se sobrepunham e pacientes receberam o lembrete duas ou três vezes. Isso levou à decisão de [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md), que substituiu esta.

## Evidências

- Commit: `2187466` (2019-06-04, "lembrete de consulta por email"; criou `app/Console/Commands/EnviarLembretes.php` e a coluna `lembrete_enviado_em`). Substituição: `d79772d` (2020-02-17).
- Arquivos: `app/Console/Kernel.php`, `docs/ARQUITETURA.md` (seção "Lembretes"), `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Lembretes: comando agendado no cron"), `contexto/slack/arquitetura.md` (2019-06-03, 15:40-15:42; 2020-02-11).
