# Etapa 5 - Pipelines CI/CD

Esta etapa cria duas pipelines de deploy com GitHub Actions.

## Autenticacao AWS

As pipelines usam OpenID Connect, OIDC.

Fluxo:

```text
GitHub Actions
  -> solicita token OIDC
  -> assume role IAM na AWS
  -> acessa ECR e ECS temporariamente
```

Nao e necessario salvar credenciais permanentes da AWS no GitHub.

O unico secret AWS necessario e:

```text
AWS_ROLE_TO_ASSUME
```

Esse valor vem do output Terraform `github_actions_role_arn`.

### Erro comum: Credentials could not be loaded

Se o GitHub Actions falhar no passo `aws-actions/configure-aws-credentials@v4` com:

```text
Credentials could not be loaded, please check your action inputs
```

normalmente significa uma destas situacoes:

- O secret `AWS_ROLE_TO_ASSUME` ainda nao foi configurado no GitHub.
- O workflow rodado ainda era uma versao antiga, sem `role-to-assume`.
- A role OIDC ainda nao foi criada com Terraform.
- A trust policy da role nao permite o repositorio, branch ou environment usados no workflow.

Neste projeto, os jobs usam `environment: dev`, entao o secret pode ser configurado em:

```text
GitHub repository -> Settings -> Environments -> dev -> Environment secrets
```

Crie:

```text
AWS_ROLE_TO_ASSUME=<output github_actions_role_arn do Terraform>
```

Tambem e possivel configurar em:

```text
GitHub repository -> Settings -> Secrets and variables -> Actions -> Repository secrets
```

mas, como o workflow usa `environment: dev`, manter o secret no environment `dev` deixa o acesso mais controlado.

## Configuracao de secrets e variables no GitHub

Como os workflows usam `environment: dev`, configure os valores em:

```text
GitHub repository
  -> Settings
  -> Environments
  -> dev
```

Dentro do environment `dev`, use:

- `Environment secrets` para valores sensiveis.
- `Environment variables` para valores nao sensiveis.

### Environment secrets

Crie estes secrets:

```text
AWS_ROLE_TO_ASSUME=<output github_actions_role_arn do Terraform>
DEPLOYTRACK_EMAIL=<email usado para login na DeployTrack>
DEPLOYTRACK_PASSWORD=<senha usada para login na DeployTrack>
```

Para a pipeline de destruicao, prefira uma role separada:

```text
AWS_TERRAFORM_ROLE_TO_ASSUME=<arn-da-role-com-permissao-de-terraform>
```

Se `AWS_TERRAFORM_ROLE_TO_ASSUME` nao existir, o workflow `destroy-dev.yml` tenta usar `AWS_ROLE_TO_ASSUME`. Isso so funciona se essa role tambem tiver permissoes suficientes para ler o state remoto e destruir os recursos.

### Environment variables

Crie estas variables:

```text
DEPLOYTRACK_HEALTH_URL=http://<alb-dns>/health
ORDERS_HEALTH_URL=http://<alb-dns>/orders/health
DEPLOYTRACK_API_BASE_URL=http://<alb-dns>
```

Para a pipeline de destruicao com Terraform state em S3:

```text
TF_STATE_BUCKET=<bucket-s3-do-terraform-state>
TF_STATE_KEY=deploytrack/dev/terraform.tfstate
TF_STATE_DYNAMODB_TABLE=<tabela-dynamodb-de-lock>
```

`TF_STATE_DYNAMODB_TABLE` e opcional. Use somente se o backend S3 foi configurado com lock em DynamoDB.

### Como obter os valores da infraestrutura

Depois de aplicar a infraestrutura, rode:

```bash
terraform -chdir=terraform/environments/dev output
```

Mapeie os outputs assim:

```text
github_actions_role_arn -> AWS_ROLE_TO_ASSUME
deploytrack_health_url  -> DEPLOYTRACK_HEALTH_URL
orders_health_url       -> ORDERS_HEALTH_URL
alb_dns_name            -> DEPLOYTRACK_API_BASE_URL, usando http://<alb_dns_name>
```

Exemplo:

```text
alb_dns_name = deploytrack-dev-alb-123456.us-east-1.elb.amazonaws.com
```

Configure:

```text
DEPLOYTRACK_API_BASE_URL=http://deploytrack-dev-alb-123456.us-east-1.elb.amazonaws.com
DEPLOYTRACK_HEALTH_URL=http://deploytrack-dev-alb-123456.us-east-1.elb.amazonaws.com/health
ORDERS_HEALTH_URL=http://deploytrack-dev-alb-123456.us-east-1.elb.amazonaws.com/orders/health
```

### Observacao sobre state local

Se a infraestrutura foi criada com state local, o arquivo `terraform.tfstate` fica na maquina onde o `terraform apply` foi executado. Nesse caso, a pipeline `destroy-dev.yml` nao consegue destruir os recursos ate que esse state seja migrado para um backend remoto, como S3.

Sem o state original, o Terraform nao tem como saber automaticamente quais recursos pertencem a essa stack.

## DeployTrack API

Workflow:

```text
.github/workflows/deploy-dev.yml
```

Fluxo:

```text
Push na main
  -> restore
  -> build
  -> test
  -> build Docker image
  -> push para ECR
  -> render ECS task definition
  -> update ECS service
  -> validar health check
```

Variaveis usadas:

- `AWS_ROLE_TO_ASSUME`: secret do GitHub.
- `DEPLOYTRACK_HEALTH_URL`: environment variable do GitHub, com valor do output Terraform `deploytrack_health_url`.

## Orders API

Workflow:

```text
.github/workflows/deploy-orders-dev.yml
```

Fluxo:

```text
Push na main
  -> restore
  -> build
  -> test
  -> build Docker image
  -> push para ECR
  -> login na DeployTrack
  -> garantir cadastro da aplicacao orders-api
  -> criar deployment Running
  -> render ECS task definition
  -> update ECS service
  -> validar health check
  -> marcar deployment Success ou Failed
```

Variaveis e secrets usados:

- `AWS_ROLE_TO_ASSUME`: secret do GitHub.
- `ORDERS_HEALTH_URL`: environment variable do GitHub, com valor do output Terraform `orders_health_url`.
- `DEPLOYTRACK_API_BASE_URL`: environment variable do GitHub, por exemplo `http://<alb-dns>`.
- `DEPLOYTRACK_EMAIL`: secret do GitHub para login na DeployTrack.
- `DEPLOYTRACK_PASSWORD`: secret do GitHub para login na DeployTrack.

## Registro de deploy da Orders API

Antes de atualizar o ECS service da Orders API, a pipeline cria:

```text
status = Running
```

Se tudo passar, atualiza para:

```text
status = Success
```

Se alguma etapa falhar depois do registro, atualiza para:

```text
status = Failed
```

Isso demonstra o principal valor da DeployTrack: rastrear deploys reais de outra aplicacao.

## Destruicao da infraestrutura dev

Workflow:

```text
.github/workflows/destroy-dev.yml
```

Essa pipeline e manual e foi desenhada para evitar destruicao acidental:

```text
Actions
  -> destroy-dev
  -> Run workflow
  -> confirmation = destroy dev
  -> apply_destroy = true
```

Fluxo:

```text
Validar confirmacao
  -> configurar credenciais AWS via OIDC
  -> inicializar Terraform com state remoto S3
  -> terraform validate
  -> terraform plan -destroy
  -> terraform show
  -> terraform apply do plano, somente se apply_destroy = true
```

Variaveis usadas no environment `dev` do GitHub:

- `TF_STATE_BUCKET`: bucket S3 onde esta o `terraform.tfstate`.
- `TF_STATE_KEY`: caminho do state no bucket. Padrao: `deploytrack/dev/terraform.tfstate`.
- `TF_STATE_DYNAMODB_TABLE`: tabela DynamoDB para lock do state, opcional.

Secrets usados:

- `AWS_TERRAFORM_ROLE_TO_ASSUME`: role OIDC com permissoes para ler o state remoto e destruir os recursos Terraform.
- `AWS_ROLE_TO_ASSUME`: fallback caso voce prefira usar o mesmo nome de secret, desde que a role tenha permissoes de Terraform.

Importante: o projeto originalmente usa state local quando voce roda `terraform init` sem backend remoto. Para destruir recursos via GitHub Actions, primeiro migre o state para um backend acessivel pela pipeline, como S3. Sem o mesmo state usado no `apply`, o Terraform nao sabe quais recursos precisa destruir.

A role criada pelo Terraform para deploy da aplicacao (`github_actions_role_arn`) foi pensada para ECR/ECS deploy e nao necessariamente possui permissoes suficientes para `terraform destroy`. Use uma role separada para operacoes de infraestrutura quando possivel.
