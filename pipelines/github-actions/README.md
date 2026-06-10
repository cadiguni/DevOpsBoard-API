# GitHub Actions

Os workflows executaveis ficam em `.github/workflows`, porque esse e o caminho que o GitHub Actions reconhece automaticamente.

Esta pasta guarda a documentacao das pipelines e as decisoes de CI/CD.

## Workflows

- `ci.yml`: restore, build e test da solution.
- `deploy-dev.yml`: build da imagem Docker, push para Amazon ECR e atualizacao do servico no ECS Fargate.
- `deploy-orders-dev.yml`: build da imagem Docker da Orders API, push para Amazon ECR, deploy no ECS Fargate e registro na DeployTrack.
- `destroy-dev.yml`: pipeline manual para `terraform plan -destroy` e `terraform apply` da infraestrutura dev.

## Autenticacao com AWS

O deploy usa OpenID Connect entre GitHub Actions e AWS IAM. Com isso, o repositorio nao precisa armazenar `AWS_ACCESS_KEY_ID` nem `AWS_SECRET_ACCESS_KEY`.

Configure no ambiente `dev` do GitHub o secret:

```text
AWS_ROLE_TO_ASSUME=arn:aws:iam::<account-id>:role/<github-actions-deploy-role>
```

A role precisa confiar no identity provider OIDC do GitHub e permitir push no ECR, leitura/escrita da task definition e update do ECS service.

Para destruir a infraestrutura com `destroy-dev.yml`, configure tambem:

```text
AWS_TERRAFORM_ROLE_TO_ASSUME=arn:aws:iam::<account-id>:role/<terraform-role>
TF_STATE_BUCKET=<bucket-s3-do-state>
TF_STATE_KEY=deploytrack/dev/terraform.tfstate
TF_STATE_DYNAMODB_TABLE=<tabela-de-lock-opcional>
```

O workflow de destroy exige confirmacao manual com o texto `destroy dev` e so executa o `terraform apply` quando `apply_destroy` estiver marcado.

## Onde configurar no GitHub

Como os jobs usam `environment: dev`, configure em:

```text
Settings -> Environments -> dev
```

Use `Environment secrets` para:

```text
AWS_ROLE_TO_ASSUME
AWS_TERRAFORM_ROLE_TO_ASSUME
DEPLOYTRACK_EMAIL
DEPLOYTRACK_PASSWORD
```

Use `Environment variables` para:

```text
DEPLOYTRACK_HEALTH_URL
ORDERS_HEALTH_URL
DEPLOYTRACK_API_BASE_URL
TF_STATE_BUCKET
TF_STATE_KEY
TF_STATE_DYNAMODB_TABLE
```

Os valores de health check e base URL vem dos outputs do Terraform:

```bash
terraform -chdir=terraform/environments/dev output
```

Mapeamento:

```text
github_actions_role_arn -> AWS_ROLE_TO_ASSUME
deploytrack_health_url  -> DEPLOYTRACK_HEALTH_URL
orders_health_url       -> ORDERS_HEALTH_URL
alb_dns_name            -> DEPLOYTRACK_API_BASE_URL
```

Para `DEPLOYTRACK_API_BASE_URL`, use `http://` antes do DNS do ALB.
