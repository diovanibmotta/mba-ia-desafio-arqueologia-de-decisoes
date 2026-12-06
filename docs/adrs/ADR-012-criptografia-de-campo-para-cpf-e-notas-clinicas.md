# ADR-012: Criptografia em nível de campo para CPF e notas clínicas, com hash para busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-03
- **Decisores:** Rafael Lima, Helena Duarte, com orientação da DPO Paula Mendes (consultoria externa)
- **Relações:** — (é pré-condição da unificação do banco; a relação está declarada na ADR-013)

## Contexto

Rafael e Helena consultaram a DPO em maio de 2022 sobre unificar os dados das clínicas num só espaço do banco (futura [ADR-013](ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md)). Em 2022-05-03 Paula Mendes respondeu por escrito: a unificação não é proibida pela LGPD, mas elimina a proteção que hoje vinha "de graça" pela separação por schema ([ADR-002](ADR-002-isolamento-por-schema-postgres-por-clinica.md)). A criptografia de disco do RDS "não basta", pois não protege contra acesso pela aplicação nem consulta mal escrita. A recepção busca paciente por CPF o tempo todo.

## Opções consideradas

1. **Confiar só na criptografia em repouso do banco gerenciado** — rejeitada pela DPO: protege contra perda de disco/backup, não contra acesso pela aplicação.
2. **Criptografar campo a campo na aplicação** (`cpf` e notas clínicas) **e guardar um hash com chave do CPF para a busca** (escolhida): "um valor calculado a partir do número com uma chave secreta, que sempre dá o mesmo resultado para o mesmo CPF mas não permite voltar ao número", chave separada do banco.
3. **Needs Input:** outras técnicas (extensão `pgcrypto` no banco, KMS/envelope encryption, tokenização) não aparecem nas fontes, nem o motivo de usar o cast `encrypted` do Laravel em vez delas — a ata de 2022-05-20 apenas registra o cast como o meio escolhido.

## Decisão

- `cpf` (em `pacientes`) e `notas_clinicas` (em `agendamentos`) passam a ser gravados criptografados pela aplicação, com o cast `encrypted` do Laravel.
- Nova coluna `cpf_hash` com HMAC-SHA256 do CPF (somente dígitos) usando chave própria (`CPF_HASH_KEY`), usada na busca e na verificação de duplicidade por CPF.
- Os dados existentes foram convertidos por comando (`1896d92`).
- **Condição registrada pela DPO e adotada em ata:** a unificação do banco só começa depois que a criptografia esteja em produção e os dados convertidos. Rafael confirmou por e-mail em 2022-05-04: "vamos fazer a criptografia antes de qualquer unificação".

## Consequências

**Positivas**
- Quem olha a tabela vê texto embaralhado; só a aplicação (com as chaves) lê; reduz o dano de uma consulta que escape do escopo de clínica ([ADR-013](ADR-013-multi-tenancy-por-tenant-id-com-escopo-global.md)).
- A busca por CPF continua funcionando (`PacienteController::busca`), sem armazenar o número em claro.

**Negativas**
- O CPF e as notas não podem ser pesquisados por `LIKE`/índice no banco; buscas por outros critérios sobre esses campos exigiriam solução própria.
- Gestão de chaves é responsabilidade da aplicação. **Needs Input:** onde e como a chave de criptografia (`APP_KEY`) e a `CPF_HASH_KEY` são guardadas e rotacionadas em produção; as fontes não descrevem (o `.env.example` traz uma chave de desenvolvimento). A rotação de `CPF_HASH_KEY` invalidaria a busca até recalcular os hashes; não há registro de procedimento.

## Evidências

- Commits: `1be1d22` (2022-05-10, criptografia de cpf e notas clínicas), `98ff77d` (2022-05-12, busca de paciente por cpf com hash), `1896d92` (2022-05-17, comando para criptografar dados existentes), `0b019de` (2022-05-24, testes de criptografia e busca por CPF).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Http/Controllers/PacienteController.php`, `config/app.php` (`cpf_hash_key`).
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (inclui a resposta de Rafael em 2022-05-04), `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
