# ADR-010: Anexos no S3, com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:** depends on [ADR-009](ADR-009-migracao-da-vps-para-aws-gerenciada.md); relates to [ADR-011](ADR-011-sessoes-de-usuario-no-redis.md)

## Contexto

Os anexos (exames e documentos enviados pela recepção) ficavam no disco local do servidor, em `storage/app/anexos`, e o download passava pelo Laravel (`docs/ARQUITETURA.md`). Em 2021-08-09 Thiago subiu a segunda instância da aplicação atrás do balanceador. Em 2021-08-10 a Clínica Movimento relatou que "o anexo sumiu": o upload caía numa instância e o download na outra, resultando em 404 intermitente (reproduzido "uma vez sim, uma vez não"). Rafael mandou tirar a segunda instância até resolver.

## Opções consideradas

1. **Manter o disco local e uma única instância** — era o estado de contorno imediato (segunda instância removida), mas inviabilizava escalar a aplicação.
2. **Armazenar no S3, com download por URL pré-assinada (`temporaryUrl`) de poucos minutos; o arquivo nunca fica público** (escolhida).
3. **Needs Input:** outras alternativas de armazenamento compartilhado (disco de rede, replicação entre instâncias) não aparecem nas fontes; a escolha do S3 foi anunciada por Rafael sem discussão registrada.

## Decisão

Mover os anexos para um bucket S3 privado. O download passa a redirecionar para uma **URL temporária** (no HEAD, validade de 10 minutos: `ArmazenamentoAnexos::VALIDADE_MINUTOS`). Thiago criou o bucket com bloqueio de acesso público e criptografia, e uma role da aplicação só com put/get; no desenvolvimento local há um serviço compatível com S3 no compose. Um comando copiou os ~41 mil arquivos existentes e atualizou o caminho no banco; Juliana conferiu as contagens e apagou os arquivos do disco local em 2021-08-19.

## Consequências

**Positivas**
- A aplicação deixa de guardar estado de arquivo local, permitindo mais de uma instância (voltaram a duas em 2021-08-18).
- O arquivo não é público; acesso exige URL assinada de curta validade, gerada depois da verificação de login/escopo da clínica.

**Negativas**
- Dependência do S3 (e, em dev, de um serviço de compatibilidade). O endpoint público das URLs assinadas precisa ser configurado à parte (`AWS_PUBLIC_ENDPOINT`, `endpoint_publico` em `config/filesystems.php`).
- A configuração do bucket (bloqueio público, criptografia, role) vive na AWS, fora do repositório: o código não prova essas propriedades.
- Os comandos de migração dos anexos foram apagados depois de executados (`d7a7363`, 2022-08-09); o caminho do arquivo agora carrega o `tenant_id` (`tenants/<id>/agendamentos/<id>/...`).

## Evidências

- Commits: `72295a3` (2021-08-10, disco s3 e serviço s3 local no compose), `1eec607` (2021-08-11, anexos no s3 com url temporária), `220dd2e` (2021-08-12, comando para migrar anexos locais para o s3), `6ac7756` (2021-08-24, content-type dos anexos), `e1f518b` (2021-09-14, testes com storage fake).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml` (serviço `s3`).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10, 09:12-11:13; 2021-08-18 a 2021-08-19), `docs/ARQUITETURA.md` (seção "Anexos", estado anterior).
