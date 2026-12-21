# Como implantar (passo a passo)

> ⚠️ Implantar cria recursos reais na sua conta AWS e pode gerar custo.
> Para este lab, o template foi validado localmente com `cfn-lint`
> (sem erros) e **não** foi implantado. Siga os passos apenas se quiser
> testar na sua conta — e apague a stack ao terminar o estudo.

## Opção 1 — Console da AWS (mais visual)

1. Abra o **AWS CloudFormation** no console e clique em **Criar stack**
   → **Com novos recursos (padrão)**.
2. Em **Preparar modelo**, escolha **Carregar um arquivo de modelo** e
   envie o `template.yaml` deste repositório.
3. Dê um nome à stack (ex.: `nuvora-ia-dev`) e ajuste os parâmetros:
   `ProjectName`, `Environment` (`dev` ou `prod`) e `PriceClass`.
4. Avance pelas telas de opções (pode manter o padrão) e, na revisão,
   confirme a criação.
5. Aguarde o status **CREATE_COMPLETE**. Na aba **Saídas (Outputs)**,
   anote `BucketName`, `DistributionId` e `SiteURL`.
6. Envie o arquivo `site/index.html` para o bucket criado (console do S3
   → bucket → **Carregar**).
7. Abra a `SiteURL` no navegador: a página deve carregar via HTTPS.
   Tente também abrir o objeto direto pelo S3 — o acesso deve ser negado,
   porque o bucket é privado e só o CloudFront (OAC) pode ler.

## Opção 2 — AWS CLI

Pré-requisito: AWS CLI instalada e autenticada na sua conta.

```bash
# Validar o template antes de qualquer coisa
aws cloudformation validate-template --template-body file://template.yaml

# Criar a stack de dev usando o arquivo de parâmetros
aws cloudformation create-stack \
  --stack-name nuvora-ia-dev \
  --template-body file://template.yaml \
  --parameters file://parameters/dev.json

# Acompanhar até CREATE_COMPLETE e ver as saídas
aws cloudformation describe-stacks --stack-name nuvora-ia-dev \
  --query "Stacks[0].Outputs"

# Publicar a página de exemplo no bucket (troque pelo BucketName da saída)
aws s3 cp site/index.html s3://<BucketName>/index.html

# Depois de atualizar arquivos, invalidar o cache do CloudFront
aws cloudfront create-invalidation \
  --distribution-id <DistributionId> --paths "/*"
```

### Atualizar com segurança (change set)

Antes de aplicar qualquer alteração no template, gere a prévia:

```bash
aws cloudformation create-change-set \
  --stack-name nuvora-ia-dev \
  --change-set-name revisao-1 \
  --template-body file://template.yaml \
  --parameters file://parameters/dev.json

aws cloudformation describe-change-set \
  --stack-name nuvora-ia-dev --change-set-name revisao-1
```

Só execute (`execute-change-set`) depois de conferir o que será criado,
alterado ou substituído.

## Limpeza ao terminar o estudo

1. Apague a stack (console ou `aws cloudformation delete-stack
   --stack-name nuvora-ia-dev`).
2. **O bucket S3 permanece**, por causa do `DeletionPolicy: Retain`.
   Esvazie e exclua o bucket manualmente no console do S3, se não for
   mais usá-lo — é essa etapa que evita custo esquecido.
3. Confira no **Billing** da AWS se não restou recurso cobrando.

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| `CREATE_FAILED` por nome de bucket | Nome já existe em outra conta; ajuste o `ProjectName`. |
| Página abre, mas arquivo novo não aparece | Cache do CloudFront; crie uma invalidação (`/*`). |
| Erro 403 ao abrir a URL | `index.html` ainda não foi enviado ao bucket, ou a distribuição ainda está propagando (pode levar alguns minutos). |
| Stack apagada, mas bucket continua | Comportamento esperado (`Retain`); limpe manualmente. |
