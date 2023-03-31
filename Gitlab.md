### Gitlab + vault jwt example

1. Включаем метод аунтификации jwt на сервере vault
```bash
vault auth enable jwt
```

2. Создаем политику доступа на сервере vault
```bash
vault policy write policy_name - <<EOF                
path "kv/data/netdev/mikrot_aeroem" {
  capabilities = [ "read" ]
}
  
path "secrets/data/ansible/inventory" {
  capabilities = [ "read" ]
}
EOF
```
3. Создаем роль для jwt на сервере vault
```bash
vault write auth/jwt/role/ROLE_NAME - <<EOF
{
  "role_type": "jwt",
  "policies": ["POLICY_NAME"],
  "token_explicit_max_ttl": 60,
  "user_claim": "user_email",
  "bound_claims_type": "glob",
  "bound_claims": {
    "project_id": "PROJECT_ID",
    "ref_protected": "true",
    "ref_type": "branch",
    "ref": "main"
  }
}
EOF
```
```bash
vault write auth/jwt/config \
    jwks_url="https://gitlab.EXAMPLE.COM/-/jwks" \
    bound_issuer="gitlab.EXAMPLE.COM"
```

4. Добавляем .gitlab-ci.yml (в примере показано получение секретов в gitlab+ansible) на сервере gitlab
```bash
stages:
  - production

.vault_vars: &vault_vars
  - export VAULT_TOKEN="$(vault write -field=token auth/jwt/login role=$VAULT_AUTH_ROLE jwt=$CI_JOB_JWT)"
  - export TF_VAR_VAULT_ADDR=$VAULT_ADDR
  - export TF_VAR_VAULT_TOKEN=$VAULT_TOKEN

variables:
  IMAGE_NAME: dujehalepa/ansible:ubuntu

deploy_production:
  stage: production 
  image: $IMAGE_NAME
  script:
    - *vault_vars
    - export BACKEND_USERNAME="$(vault kv get -field=username kv2/prod/terraform-init )"
    - echo $BACKEND_USERNAME
    when: always
```
### Gitlab Terraform backend
1. Прописываем http бекенд
```bash
terraform {
  backend "http" {
  }
}
```

2. Инициализируем Terraform c ключами ниже
 - PROJECT_ID - ID проекта
 - USERNAME - имя пользователя
 - TOKEN - сгенерированный токен

```bash
terraform init \
  -backend-config=address=https://gitlab.corp.aeroem.ru/api/v4/projects/$PROJECT_ID/terraform/state/tfstate \
  -backend-config=lock_address=https://gitlab.corp.aeroem.ru/api/v4/projects/$PROJECT_ID/terraform/state/tfstate/lock \
  -backend-config=unlock_address=https://gitlab.corp.aeroem.ru/api/v4/projects/$PROJECT_ID/terraform/state/tfstate/lock \
  -backend-config=username=$USERNAME \
  -backend-config=password=$TOKEN \
  -backend-config=lock_method=POST \
  -backend-config=unlock_method=DELETE \
  -backend-config=retry_wait_min=5
  ```
  [Ссылка на документацию](https://docs.gitlab.com/ee/user/infrastructure/iac/terraform_state.html)

### Создание и передача токена для доступа к репозиториям gitlab

Создание токена gitlab:

Project_name > Settings > Repository > Deploy tokens
Указать name,username и задать права

Перевод username:password в токен осуществляется через base64:
```
echo -n "username:password" | base64
```

