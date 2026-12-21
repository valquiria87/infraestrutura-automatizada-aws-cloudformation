# Infraestrutura Automatizada com AWS CloudFormation ☁️

Laboratório da **DIO** sobre **infraestrutura como código (IaC)**: um template
do AWS CloudFormation que cria, de forma automatizada e repetível, a
infraestrutura de um **site estático seguro** — bucket S3 privado entregue
pelo CloudFront com HTTPS.

O cenário é real para mim: é a base que eu usaria para publicar a página da
**NUVORA IA**, minha marca de agentes de IA, automação e vídeo.

![Diagrama da arquitetura: visitante acessa via HTTPS o CloudFront, que lê os arquivos de um bucket S3 privado usando Origin Access Control; tudo criado pelo template do CloudFormation](images/arquitetura.svg)

## 🎯 Objetivo do desafio

- Aplicar os conceitos de IaC em um ambiente prático, com template em YAML;
- Documentar o processo técnico de forma clara e estruturada;
- Usar o GitHub para compartilhar a documentação e o código da infraestrutura;
- Trabalhar **padronização, replicação e segurança** no provisionamento em nuvem.

## 🏗️ O que o template cria

| Recurso | Papel na arquitetura |
|---|---|
| `AWS::S3::Bucket` | Guarda os arquivos do site. **Privado**: Public Access Block ligado, criptografia AES256, versionamento e ciclo de vida por ambiente. |
| `AWS::CloudFront::OriginAccessControl` | Identidade com que o CloudFront acessa o bucket (OAC, assinatura SigV4) — substitui o antigo OAI. |
| `AWS::CloudFront::Distribution` | Porta de entrada pública: HTTPS obrigatório, cache global, compressão e página inicial como objeto padrão. |
| `AWS::S3::BucketPolicy` | Só **esta** distribuição CloudFront pode ler os objetos (condição `AWS:SourceArn`). O link direto do S3 não funciona. |

E ainda: **parâmetros** (`ProjectName`, `Environment`, `PriceClass`),
**mapping** de configurações por ambiente, **tags padronizadas**,
**outputs** com a URL do site e `DeletionPolicy: Retain` no bucket para
não perder arquivos ao apagar a stack.

## 📁 Estrutura do repositório

```text
.
├── template.yaml                  # Template CloudFormation (YAML)
├── parameters/
│   ├── dev.json                   # Parâmetros do ambiente de desenvolvimento
│   └── prod.json                  # Parâmetros do ambiente de produção
├── site/
│   └── index.html                 # Página de exemplo para publicar no bucket
├── docs/
│   ├── anotacoes-e-insights.md    # Conceitos, decisões de segurança e erros comuns
│   └── como-implantar.md          # Passo a passo (console e CLI), custos e limpeza
└── images/
    └── arquitetura.svg            # Diagrama da arquitetura
```

## 🔁 Padronização e replicação

O mesmo template atende `dev` e `prod` sem edição: mudam apenas os arquivos
de parâmetros e os valores do `Mapping` (versionamento suspenso em `dev`,
ativo em `prod`, com retenções diferentes de versões antigas). O nome do
bucket é montado automaticamente com projeto, ambiente, conta e região —
único a cada implantação, sem nome inventado na mão.

## 🔐 Segurança, em resumo

- Nada de bucket público: acesso só via CloudFront com OAC;
- HTTPS obrigatório (`redirect-to-https`) e criptografia em repouso;
- Política do bucket restrita à distribuição específica da stack;
- Atualizações revisadas com **change set** antes de aplicar;
- Exclusão de dados como decisão consciente (`Retain` + limpeza manual).

Detalhes e o porquê de cada decisão estão em
[`docs/anotacoes-e-insights.md`](docs/anotacoes-e-insights.md).

## ✅ Validação

O template foi validado localmente com o **cfn-lint** (ferramenta oficial
de lint para CloudFormation) e passou **sem erros**.

> ⚠️ Este repositório entrega o template e a documentação do laboratório.
> Nenhum recurso foi implantado na AWS para esta entrega — implantar cria
> recursos reais e pode gerar custo. O passo a passo seguro (console e CLI,
> change sets, invalidação de cache e limpeza completa) está em
> [`docs/como-implantar.md`](docs/como-implantar.md).

## 💭 O que eu aprendi

Automatizar infraestrutura é o mesmo princípio que aplico nos meus agentes
de IA: processo repetível e documentado vale mais do que clique manual que
só uma pessoa sabe refazer. Com IaC, a infraestrutura vira código —
versionável no GitHub, revisável antes de aplicar e recriável em minutos,
em qualquer ambiente, do mesmo jeito.

## 🔗 Referências

- [AWS CloudFormation — Guia do usuário](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [Automatizando com AWS CloudFormation (documentação da AWS)](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/gettingstarted.templatebasics.html)
- [Restringir o acesso a uma origem do Amazon S3 com OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [GitHub Quick Start / Formação GitHub Certification (DIO)](https://github.com/digitalinnovationone/github-quick-start)

---

Feito por **Valquíria Ribeiro Coelho** · **NUVORA IA** — agentes de IA, automação e vídeo
GitHub: [@valquiria87](https://github.com/valquiria87) · Instagram: [@nuvora.ia.valquiria](https://www.instagram.com/nuvora.ia.valquiria)
