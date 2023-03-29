# Vault install(рекомендуется установка c помощью пакетного менеджера)
1. [Install vault](https://www.hashicorp.com/official-packaging-guide)
2. Change /etc/environment
```bash
sudo sh -c "echo 'VAULT_ADDR="https://vault:8200"' >> /etc/environment"
```
3. Change vault config /etc/vault.d/vault.hcl
```bash
ui = "true"
disable_mlock = "true"
api_addr = "https://vault:8200"

listener "tcp" {
  address     = "0.0.0.0:8200"
  tls_disable = "false"
  tls_cert_file = "/opt/vault/tls/tls.crt"
  tls_key_file = "/opt/vault/tls/tls.key"
}

storage "file" {
  path = "/opt/vault/data"
}
```
generate ssl certs with script ./vault_tls_create.sh
```bash
#!/bin/bash

VAULT_DNS=vault
CERT_DIR=/etc/ssl/certs
VAULT_CERT_DIR=/opt/vault/tls

openssl req -x509 -nodes -newkey rsa:4096 -keyout $CERT_DIR/tls.key -out $CERT_DIR/tls.crt -days 3650 -subj "/CN=$VAULT_DNS" -extensions SAN -config <(cat /etc/ssl/openssl.cnf <(printf "[SAN]\nsubjectAltName=DNS:$VAULT_DNS")) -sha256

cp $CERT_DIR/tls.crt $VAULT_CERT_DIR/
cp $CERT_DIR/tls.key $VAULT_CERT_DIR/

chmod 600 $VAULT_CERT_DIR/tls.crt $VAULT_CERT_DIR/tls.key
chown vault:vault $VAULT_CERT_DIR/tls.crt $VAULT_CERT_DIR/tls.key
```
```bash
sudo chmod +x ./vault_tls_create.sh && sudo bash ./vault_tls_create.sh
```
# Управляем vault через terraform
Создаем файлы:
main.tf
```bash
terraform {
  required_providers {
          vault = {
      source = "hashicorp/vault"
      version = "3.14.0"
    }
  }
}


provider "vault" {
  address = "https://vault:8200"
}
```
resources.tf
```bash
resource "vault_generic_secret" "my_secret" {
  path = "kv2/my_app/my_secret"
  data_json = jsonencode({
    username = "m2rer_asdasd"
    password = "3my_password"
  })
}
```
Скрыто экспортируем VAULT_TOKEN в файл
```bash
read -s VAULT_TOKEN && echo "$VAULT_TOKEN" > ~/vault_token 2>/dev/null
```
Выполняем команду для инициализации
```bash
terraform init
```
запускаем проверку и выполняем запись секретов на сервер vault
```bash
terraform validate
terraform plan
terraform apply
```



