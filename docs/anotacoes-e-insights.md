# Anotações e insights — Automatizando com AWS CloudFormation

Material de apoio aos meus estudos, a partir do laboratório da DIO.

## O conceito em uma frase

**Infraestrutura como código (IaC):** em vez de clicar no console para criar
cada recurso, eu descrevo a infraestrutura em um arquivo (template YAML/JSON)
e o CloudFormation cria, atualiza e remove tudo de forma repetível.

## Vocabulário que eu precisei dominar

| Termo | O que é, em linguagem simples |
|---|---|
| **Template** | O arquivo (YAML ou JSON) que descreve os recursos desejados. É a "receita". |
| **Stack** | O conjunto de recursos criado a partir de um template. É o "prato pronto" — gerenciado como uma unidade. |
| **Parâmetro** | Valor de entrada do template (ex.: ambiente `dev`/`prod`). Permite reusar o mesmo template sem editar o arquivo. |
| **Mapping** | Tabela de consulta dentro do template (ex.: configurações diferentes por ambiente). |
| **Função intrínseca** | Funções do próprio CloudFormation, como `!Ref`, `!Sub`, `!GetAtt` e `!FindInMap`, para referenciar recursos e montar valores. |
| **Output** | Valor que a stack devolve ao final (ex.: a URL do site). Pode ser exportado para outras stacks. |
| **Change set** | Prévia do que uma atualização vai criar, alterar ou apagar — antes de aplicar. |
| **Rollback** | Se algo falha na criação/atualização, o CloudFormation desfaz o que fez para não deixar a infraestrutura pela metade. |
| **Drift** | Quando alguém altera um recurso manualmente no console e ele "descola" do template. |

## Decisões de segurança deste projeto (e o porquê)

1. **Bucket S3 privado, nunca público.** Site estático antigo costumava usar
   bucket público. Hoje o padrão recomendado é bucket privado + CloudFront.
2. **Origin Access Control (OAC)** em vez do antigo OAI: o CloudFront assina
   as requisições (SigV4) e a política do bucket só aceita **aquela**
   distribuição específica (condição `AWS:SourceArn`). Nem o link direto
   do S3 abre os arquivos.
3. **Public Access Block ligado nas quatro frentes**, para nenhum clique
   distraído tornar o bucket público depois.
4. **Criptografia em repouso** (SSE-S3/AES256) e **HTTPS obrigatório**
   (`redirect-to-https`) no CloudFront.
5. **`DeletionPolicy: Retain` no bucket:** apagar a stack não apaga os
   arquivos. Em estudo isso exige limpeza manual consciente — e é exatamente
   essa a ideia: exclusão de dados deve ser uma decisão, não um acidente.

## Padronização e replicação

- O **mesmo template** cria os ambientes `dev` e `prod`; o que muda são os
  parâmetros (`parameters/dev.json` e `parameters/prod.json`) e o `Mapping`
  de configurações (versionamento e retenção de versões antigas).
- O nome do bucket é montado com `!Sub` usando projeto, ambiente, conta e
  região — único sem eu precisar inventar um nome novo a cada implantação.
- **Tags padronizadas** (`Project`, `Environment`, `ManagedBy`) em todos os
  recursos: facilita achar, auditar e controlar custo depois.

## Erros comuns que aprendi a evitar

- **Editar recurso na mão no console** depois de criado pela stack: gera
  drift e a próxima atualização pode sobrescrever a alteração manual.
- **Esquecer que bucket com arquivos não é apagado** junto com a stack
  (aqui, de propósito, por causa do `Retain`).
- **Confundir 403 com erro de permissão do site:** bucket privado responde
  403 para objeto inexistente; por isso o template trata 403/404 devolvendo
  a página inicial.
- **Atualizar sem change set:** em ambiente real, sempre olhar a prévia do
  que vai mudar — principalmente recursos que podem ser substituídos
  (recriados) numa atualização.

## Custos (atenção antes de implantar)

Este repositório **não** implanta nada sozinho: é o template e a
documentação. Se eu criar a stack na minha conta, S3 e CloudFront podem
gerar custo conforme uso e região (há faixas gratuitas, mas elas têm
limites). Regra prática que adotei: implantar para estudar, conferir a
fatura e **apagar a stack ao terminar** (lembrando da limpeza manual do
bucket retido).

## Como isso se conecta com o meu trabalho

Trabalho com agentes de IA e automação para vendas e atendimento. A mesma
lógica vale aqui: processo repetível, documentado e seguro vale mais do
que clique manual que só eu sei refazer. Infraestrutura descrita em código
é, no fundo, automação aplicada à nuvem.
