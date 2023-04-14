# IaC CI/CD Proxmox

С чем будем работать:
- Proxmox
- Gitlab
- Vault
- Terraform
- Docker

## Предварительные требования
Необходимо установить и сконфигурировать сервера Proxmox Gitlab и Vault
- [Установка Proxmox](https://www.proxmox.com/en/proxmox-ve/get-started)
- [Установка Vault](https://developer.hashicorp.com/vault/docs/install)
- [Установка Gitlab](https://packages.gitlab.com/gitlab/gitlab-ce/install)
Создать docker образ с установленными пакетами terraform,vault,ansible
Dockerfile
```
FROM debian:stable-slim

ARG TERRAFORM_VERSION=1.4.5
ARG VAULT_VERSION=1.13.1
ARG HVAC_VERSION=1.1.0
ARG ANSIBLE_VERSION=7.4.0

RUN export DEBIAN_FRONTEND=noninteractive \
&& apt-get update \
&& apt-get install -qqy --no-install-recommends git openssh-client python3-pip curl unzip \
&& pip install --no-cache-dir hvac==${HVAC_VERSION} \
&& pip3 install --no-cache-dir ansible==${ANSIBLE_VERSION} \
&& curl -L -o terraform_${TERRAFORM_VERSION}_linux_amd64.zip https://releases.hashicorp.com/terraform/${TERRAFORM_VERSION}/terraform_${TERRAFORM_VERSION}_linux_amd64.zip \
&& unzip terraform_${TERRAFORM_VERSION}_linux_amd64.zip \
&& mv terraform /usr/local/bin/ \
&& curl -L -o vault_${VAULT_VERSION}_linux_amd64.zip https://releases.hashicorp.com/vault/${VAULT_VERSION}/vault_${VAULT_VERSION}_linux_amd64.zip \
&& unzip vault_${VAULT_VERSION}_linux_amd64.zip \
&& mv vault /usr/local/bin/ \
&& chmod +x /usr/local/bin/terraform \
&& chmod +x /usr/local/bin/vault \
&& rm terraform_${TERRAFORM_VERSION}_linux_amd64.zip vault_${VAULT_VERSION}_linux_amd64.zip \
&& apt-get autoremove -qqy curl unzip \
&& apt-get clean \
&& rm -rf /var/lib/apt/lists/*

CMD ansible --version && terraform -version && vault -version

```

### Proxmox
После базовой установки Proxmox выполняем шаги:
1. Создаем пользователя terraform-prov и назначаем права доступа
```bash
pveum role add TerraformProv -privs "VM.Allocate VM.Clone VM.Config.CDROM VM.Config.CPU VM.Config.Cloudinit VM.Config.Disk VM.Config.HWType VM.Config.Memory VM.Config.Network VM.Config.Options VM.Monitor VM.Audit VM.PowerMgmt Datastore.AllocateSpace Datastore.Audit"
pveum user add terraform-prov@pve --password <password>
pveum aclmod / -user terraform-prov@pve -role TerraformProv
```

2. Создаем скрипт для образа 

Скрипт для Debian 11./template-debian.sh
```bash
vim ./template-debian11.sh
```
```
ВАЖНО! Сниппет файл обязательно должен иметь имя vendor.yml
ВАЖНО! ip в переменной CI_IP должен иметь доступ в интернет для первоначальной установки пакетов 
```
```bash
#!/bin/bash
# Download and create Debian 11 Cloud template for Proxmox 

export IMAGENAME="debian-11-generic-amd64.qcow2"
export IMAGEURL="https://cloud.debian.org/images/cloud/bullseye/latest/"
export STORAGE="thin"
export SNIPPET_STORAGE="local"
export SNIPPET_FILE="/var/lib/vz/snippets/vendor.yml"
export VMNAME="template-Debian-11"
export VMID=706
export CPU="host"
export VMMEM=2048
export VM_NETWORK="--net0 virtio,bridge=vmbr0"
export CI_IP="ip=192.168.2.188/24,gw=192.168.2.1"
export DNS="8.8.8.8"

#Create snippet vendor.yml
cat > ${SNIPPET_FILE} << 'EOF'
#cloud-config
package_upgrade: true
packages:
  - qemu-guest-agent
  - locales-all
runcmd:
- systemctl enable qemu-guest-agent 
- systemctl start qemu-guest-agent
EOF

#Create template
  if [ ! -f "${IMAGENAME}" ]; then
    wget -O ${IMAGENAME} --continue ${IMAGEURL}/${IMAGENAME}
  fi
qm create ${VMID} --name ${VMNAME} --memory ${VMMEM} ${VM_NETWORK} &&
qm importdisk ${VMID} ${IMAGENAME} ${STORAGE} &&
qm set ${VMID} --scsihw virtio-scsi-pci --scsi0 ${STORAGE}:vm-${VMID}-disk-0 &&
qm set ${VMID} --ide2 ${STORAGE}:cloudinit &&
qm set ${VMID} --boot c --bootdisk virtio0 &&
qm set ${VMID} -onboot 1 &&
qm set ${VMID} --agent enabled=1 &&
qm set ${VMID} --cpu "${CPU}" &&
qm set ${VMID} --serial0 socket &&
qm set ${VMID} --cicustom "vendor=${SNIPPET_STORAGE}:snippets/vendor.yml" && 
qm set ${VMID} --ipconfig0 $CI_IP
qm set ${VMID} --nameserver $DNS
qm start ${VMID}
sleep 120
qm stop ${VMID}
qm template ${VMID} &&
echo "TEMPLATE ${VMNAME} successfully created!"
```
3. Даем права на исполнение и запускаем создание образа
```bash
chmod +x ./template-debian11.sh && sh ./template-debian11.sh
```

# Gitlab
1. Создаем новый проект
2. Устанавливаем переменные ci/cd Settings > CI/CD > Variables
- GITLAB_SERVER = https://gitlab.exemple.com
- IMAGE_NAME = dujehalepa/tf-ansible-vault
- PROJECT_ID = 769
- VAULT_ADDR = https://vault.exemple.com:8200
- VAULT_AUTH_ROLE = ROLE_NAME
# Terraform
1. Создаем ```terraform/prod/main.tf```
```bash
terraform {
  required_providers {
    proxmox = {
      source  = "telmate/proxmox"
      version = "2.9.11"
    }
    vault = {
      source = "hashicorp/vault"
      version = "3.14.0"
    }
  }
}

provider "vault" {
  skip_tls_verify = false
}

provider "proxmox" {
  pm_tls_insecure = true
  pm_api_url      = data.vault_generic_secret.proxmox.data["api_url"]
  pm_user         = data.vault_generic_secret.proxmox.data["api_user"]
  pm_password     = data.vault_generic_secret.proxmox.data["api_pass"]
}
```
2. Создаем ```terraform/prod/backend.tf```
```bash
terraform {
  backend "http" {
  }
}
```
3. Создаем ```terraform/prod/data.tf```
```
data "vault_generic_secret" "proxmox" {
  path = "PATH/TO/KV"
}

data "vault_generic_secret" "RESOURCE_NAME" {
  path = "PATH/TO/KV"  
}
```
4. Создаем ```terraform/prod/vm-VMNAME.tf```
```
resource "proxmox_vm_qemu" "RESOURCE-NAME" {
  name        = "vm-name"
  vmid        = "150"
  target_node = "NODE_NAME"
  clone       = "TEMPLATE-NAME"
  os_type     = "cloud-init"
  
  #Settings
  onboot = true
  boot   = "order=scsi0"
  agent  = 0
  
  #Hardware
  cores   = 2
  sockets = 1
  cpu     = "kvm64"
  memory  = 4096
  scsihw  = "virtio-scsi-pci"
  
  disk {
    type     = "scsi"
    size     = "30G"
    storage  = "thin"
  }
  
  network {
    bridge = "vmbr0"
    model  = "virtio"
    tag    = "-1"
  }
  
  network {
    bridge = "vmbr1"
    model  = "virtio"
    tag    = "-1"
  }
  
  #cloudint
  cicustom   = "vendor=local:snippets/vendor.yml"
  ciuser     = data.vault_generic_secret.RESOURCE-NAME.data["ci_user"]
  cipassword = data.vault_generic_secret.RESOURCE-NAME.data["ci_pass"]
  sshkeys    = data.vault_generic_secret.RESOURCE-NAME.data["ci_ssh_pub"]
  ipconfig0  = "ip=192.168.2.174/24,gw=192.168.2.1"
  nameserver = "8.8.8.8 1.1.1.1"
}

output "betting-gw-prod-ws" {
  value = {
    name     = proxmox_vm_qemu.betting-gw-prod-ws.name
    ip       = regex("ip=(\\d+.\\d+.\\d+.\\d+)", proxmox_vm_qemu.betting-gw-prod-ws.ipconfig0)[0]
    ssh_port = "10${proxmox_vm_qemu.betting-gw-prod-ws.vmid}"
  }
}
```
4. Создаем ```terraform/prod/vm-VMNAME2.tf```
resource "proxmox_vm_qemu" "RESOURCE-NAME" {
  count       = 3
  name        = "RESOURCE-NAME-n${count.index + 1}-ws"
  vmid        = "${count.index + 160}"
  target_node = "betting-prod-pve-ws"
  clone       = "template-Debian-11"
  os_type     = "cloud-init"
  
  #Settings
  onboot = true
  boot   = "order=scsi0"
  agent  = 0
  
  #Hardware
  cores   = 8
  sockets = 1
  cpu     = "kvm64"
  memory  = 8192
  scsihw  = "virtio-scsi-pci"
  
  disk {
    type     = "scsi"
    size     = "100G"
    storage  = "thin"
  }
  
  network {
    bridge = "vmbr1"
    model  = "virtio"
    tag    = "-1"
  }
  
  #cloudint
  cicustom   = "vendor=local:snippets/vendor.yml"
  ciuser     = data.vault_generic_secret.RESOURCE-NAME.data["ci_user"]
  cipassword = data.vault_generic_secret.RESOURCE-NAME.data["ci_pass"]
  sshkeys    = data.vault_generic_secret.RESOURCE-NAME.data["ci_ssh_pub"]
  ipconfig0  = "ip=10.42.2.${count.index + 2}/24,gw=10.42.2.1"
  nameserver = "8.8.8.8 1.1.1.1"
}

output "OUTPUT-NAME" {
  value = [
    for i in proxmox_vm_qemu.RESOURCE-NAME : {
      name     = i.name
      ip       = regex("ip=(\\d+.\\d+.\\d+.\\d+)", i.ipconfig0)[0]
      ssh_port = "10${i.vmid}"
    }
  ]
}


3. Создаем файл .gitlab-ci.yml в корне проекта используя Downstream pipeline
```yml
stages:
  - terraform-prod

terraform-prod:
  stage: terraform-prod
  trigger:
    include:
      - "terraform/prod/.gitlab-ci-terraform.yml"
    strategy: depend 
  rules:
    - changes:
        - "terraform/**/*"
        - "ansible/**/*"
```
4. Создаем ```/terraform/prod/.gitlab-ci-terraform.yml```
```yml
default:
  tags:
    - ci-runner

image: $IMAGE_NAME

variables:
  MAIN_BRANCH: "main"  
  TF_ROOT: ${CI_PROJECT_DIR}/terraform/prod
  ANSIBLE_ROOT: ${CI_PROJECT_DIR}/ansible

stages:
  - init
  - validate
  - plan
  - apply
  - inventory
    
cache:
  key: "${CI_COMMIT_REF_SLUG}"
  paths:
    - ${TF_ROOT}/.terraform
    - ${TF_ROOT}/.terraform.lock.hcl

.vault_vars: &vault_vars
  - export VAULT_SKIP_VERIFY=true
  - export VAULT_TOKEN="$(vault write -field=token auth/jwt/login role=$VAULT_AUTH_ROLE jwt=$CI_JOB_JWT)"
  - export TF_VAR_VAULT_ADDR=$VAULT_ADDR
  - export TF_VAR_VAULT_TOKEN=$VAULT_TOKEN
  - export BACKEND_USERNAME="$(vault kv get -field=username PATH/TO/KV )" # Вставьте свои значения
  - export BACKEND_TOKEN="$(vault kv get -field=token PATH/TO/KV )" # Вставьте свои значения

.vault_ansible_vars: &vault_ansible_vars
  - export ANSIBLE_HASHI_VAULT_ADDR="$VAULT_ADDR"
  - export ANSIBLE_HASHI_VAULT_TOKEN="$VAULT_TOKEN"
  - export ANSIBLE_HASHI_VAULT_AUTH_METHOD="jwt"
  - export ANSIBLE_HASHI_VAULT_ROLE_ID="$VAULT_AUTH_ROLE"
  - export ANSIBLE_HASHI_VAULT_JWT="$CI_JOB_JWT"


terraform_init:
  stage: init
  script:
    - *vault_vars
    - export TF_VAR_GITLAB_SERVER=$GITLAB_SERVER
    - export TF_VAR_PROJECT_ID=$PROJECT_ID
    - export TF_VAR_BACKEND_USERNAME=$BACKEND_USERNAME
    - export TF_VAR_BACKEND_TOKEN=$BACKEND_TOKEN
    # terraform init
    - cd ${TF_ROOT}
    - |
      terraform init \
      -backend-config=address=$GITLAB_SERVER/api/v4/projects/$PROJECT_ID/terraform/state/tfstate \
      -backend-config=lock_address=$GITLAB_SERVER/api/v4/projects/$PROJECT_ID/terraform/state/tfstate/lock \
      -backend-config=unlock_address=$GITLAB_SERVER/api/v4/projects/$PROJECT_ID/terraform/state/tfstate/lock \
      -backend-config=username=$BACKEND_USERNAME \
      -backend-config=password=$BACKEND_TOKEN \
      -backend-config=lock_method=POST \
      -backend-config=unlock_method=DELETE \
      -backend-config=retry_wait_min=5
  rules:
    - when: always
    - if: '$CI_COMMIT_BRANCH == $MAIN_BRANCH'


terraform_validate:
  stage: validate
  script:
    - terraform validate
  rules:
    - when: always
    - if: '$CI_COMMIT_BRANCH == $MAIN_BRANCH'

terraform_plan:
  stage: plan
  script:
    - *vault_vars
    - cd ${TF_ROOT}
    - terraform plan
  needs:
    - terraform_validate
  rules:
    - when: always
    - if: '$CI_COMMIT_BRANCH == $MAIN_BRANCH'

terraform_apply:
  stage: apply
  script:
    - *vault_vars
    - cd ${TF_ROOT}
    # - export TF_LOG=DEBUG
    - terraform apply -auto-approve
    - terraform output -json > ${ANSIBLE_ROOT}/output.json
  artifacts:
    paths:
      - ${ANSIBLE_ROOT}/output.json 
  needs:
    - terraform_plan
  rules:
    - when: manual
    - if: '$CI_COMMIT_BRANCH == $MAIN_BRANCH'

inventory:
  stage: inventory
  script:
    - *vault_vars
    - *vault_ansible_vars
    - cd ${ANSIBLE_ROOT}
    - ansible-playbook ./site-tf-parsing.yml -e "include_vars=prod_vars.yml" 
  needs:
    - terraform_apply
  rules:
    - when: always
    - if: '$CI_COMMIT_BRANCH == $MAIN_BRANCH'
```

# Vault

1. Включаем метод аунтификации jwt на сервере vault
```bash
vault auth enable jwt
```

2. Создаем политику доступа на сервере vault
```
Важно! Если используется kv версии 2 то путь должен быть "PATH/data/TO/KV"
```
```bash
vault policy write POLICY_NAME - <<EOF                
path "PATH/TO/KV" {
  capabilities = [ "read" ]
}
  
path "auth/token/create" {
  capabilities = [ "update" ]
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

Docs:
- https://registry.terraform.io
- https://www.terraform.io
- https://cloud.yandex.com/en/docs/tutorials/infrastructure-management/terraform-quickstart

### Смена репозитроия
 Если оффициальный репозиторий не доступен отредактируйте файл конфигурации ~/.terraformrc
```bash
vim ~/.terraformrc
```
2. Вставьте репозиторий Яндекса
```bash
provider_installation {
  network_mirror {
    url = "https://terraform-mirror.yandexcloud.net/"
    include = ["registry.terraform.io/*/*"]
  }
  direct {
    exclude = ["registry.terraform.io/*/*"]
  }
}
```

Создаем файлы конфигурации
```bash
vim ./main.tf
```
Содержание main.tf
```bash
terraform {
  required_providers {
    proxmox = {
      source  = "telmate/proxmox"
      version = ">=2.9.11"
    }
  }
}

provider "proxmox" {
  pm_tls_insecure = true
  pm_api_url      = var.api_url
  pm_user         = var.api_user
  pm_password     = var.api_pass
  pm_otp          = ""
}
Содержание resource.tf
```bash
### elk-test
resource "proxmox_vm_qemu" "elk-test" {
  count       = 3 
  name        = "elk${count.index + 1}-test"
  target_node = "pve-test"
  clone       = "template-Debian-11"
  os_type     = "cloud-init"
  #Settings
  onboot = true
  boot   = "order=virtio0"
  agent  = 1
  # Hardware
  cores   = 2
  sockets = 1
  cpu     = "kvm64"
  memory  = 8196
  scsihw  = "virtio-scsi-pci"
  disk {
    size    = "10G"
    storage = "local-btrfs"
    type    = "virtio"
  }
  network {
    bridge = "vmbr0"
    model  = "virtio"
    tag    = "-1"
  }

  cicustom = "vendor=local:snippets/vendor.yml"
  #cloudint
  ciuser     = var.ssh_user_elk-test
  cipassword = var.ssh_pass_elk-test
  nameserver = "8.8.8.8"
  sshkeys    = <<-EOT
ssh-rsa AAAAB3NzaC1yc2EAAAADAQ...
    EOT
  ipconfig0  = "ip=192.168.2.2${count.index + 30}/24,gw=192.168.2.1"
}

### elk
resource "proxmox_vm_qemu" "vm-test" {
  count       = 3 
  name        = "vm-test"
  target_node = "pve-test"
  clone       = "template-Debian-11"
  os_type     = "cloud-init"
  #Settings
  onboot = true
  boot   = "order=virtio0"
  agent  = 1
  # Hardware
  cores   = 2
  sockets = 1
  cpu     = "kvm64"
  memory  = 8196
  scsihw  = "virtio-scsi-pci"
  disk {
    size    = "10G"
    storage = "local-btrfs"
    type    = "virtio"
  }
  network {
    bridge = "vmbr0"
    model  = "virtio"
    tag    = "-1"
  }
  #cloudint
  cicustom = "vendor=local:snippets/vendor.yml"
  ciuser     = var.ssh_user_vm-test
  cipassword = var.ssh_pass_vm-test
  nameserver = "8.8.8.8"
  sshkeys    = <<-EOT
ssh-rsa AAAAB3NzaC1yc2EAAAADAQ...
    EOT
  ipconfig0  = "ip=192.168.2.2/24,gw=192.168.2.1"
}
```

Создаем variables.tf
```bash
# elk-test
variable "ssh_user_elk-test" {
  type = string
  sensitive = true
}
variable "ssh_pass_elk-test" {
  type = string
  sensitive = true
}
# hwts-test
variable "ssh_user_vm-test" {
  type = string
  sensitive = true
}
variable "ssh_pass_vm-test" {
  type = string
  sensitive = true
}
```
Создаем variables.auto
```bash
# vm-test
ssh_user_vm-test = "slotadmin"
ssh_pass_vm-test = "icueJgfqQ1#0"

# elk-test
ssh_user_elk-test = "slotadmin"
ssh_pass_elk-test = "1cuaJgfqQ4440"

```
Проведем инициализацию Terraform в рабочей директории проекта
```bash
terraform init .
```
Выполним проверку синтаксиса конфигурации
```bash
terraform validate
```
Выполним планирование изменений в инфраструктуре
```bash
terraform plan
```
Применяем изменения
```bash
terraform apply
```



