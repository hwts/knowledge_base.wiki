# Vault install
1. [Install vault](https://www.hashicorp.com/official-packaging-guide)
2. Change /etc/hosts
```bash
127.0.0.1 localhost vault
```
3. Change vault config
```bash
sudo vim /etc/vault/vault.hcl
```
Exemple with storage type - file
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
```bash

sudo systemctl enable vault
sudo systemctl start vault
sudo systemctl status vault
```
