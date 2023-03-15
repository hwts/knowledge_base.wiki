# IaC Proxmox

Инструменты
- Proxmox
- terraform
- vault
- gitlab


## Proxmox install
Устанавливаем Proxmox
- [Установка Proxmox](https://www.proxmox.com/en/proxmox-ve/get-started)

Создаем пользователя terraform-prov и назначаем еме права доступа
```bash
pveum role add TerraformProv -privs "VM.Allocate VM.Clone VM.Config.CDROM VM.Config.CPU VM.Config.Cloudinit VM.Config.Disk VM.Config.HWType VM.Config.Memory VM.Config.Network VM.Config.Options VM.Monitor VM.Audit VM.PowerMgmt Datastore.AllocateSpace Datastore.Audit"
pveum user add terraform-prov@pve --password <password>
pveum aclmod / -user terraform-prov@pve -role TerraformProv
```

Создаем скрипт для образа (на выбор Ubuntu или CentOS)

Скрипт для Ubuntu-22.04 
```bash
vim ./template-ubuntu22.sh
```

```bash
#!/bin/bash

# Download and create Ubuntu 22.04 Cloud template for Proxmox 

export IMAGENAME="jammy-server-cloudimg-amd64.img"
export IMAGEURL="https://mirror.yandex.ru/ubuntu-cloud-images/jammy/current/"
export STORAGE="local-btrfs"
export VMNAME="template-ubuntu2204"
export VMID=700
export VMMEM=2048
export VM_NETWORK="--net0 virtio,bridge=vmbr0"
export CPU="kvm64"

if [ ! -f "${IMAGENAME}" ]; then
wget -O ${IMAGENAME} --continue ${IMAGEURL}/${IMAGENAME}
fi
qm create ${VMID} --name ${VMNAME} --memory ${VMMEM} ${VM_NETWORK} &&
qm importdisk ${VMID} ${IMAGENAME} ${STORAGE} &&
qm set ${VMID} --scsihw virtio-scsi-pci --virtio0 ${STORAGE}:${VMID}/vm-${VMID}-disk-0.raw &&
qm set ${VMID} --ide2 ${STORAGE}:cloudinit &&
qm set ${VMID} --boot c --bootdisk virtio0 &&
qm set ${VMID} -onboot 1 &&
qm set ${VMID} --agent enabled=1 &&
qm set ${VMID} --cpu "${CPU}" &&
qm set ${VMID} --serial0 socket --vga serial0 &&
qm template ${VMID} &&
echo "TEMPLATE ${VMNAME} successfully created!"
```
Скрипт для CentOS-9 Stream ./template-centos.sh
```bash
vim ./template-centos9.sh
```
```bash
#!/bin/bash

# Download and create CentOS-9 Cloud template for Proxmox 

export IMAGENAME="CentOS-Stream-9-Cloud.qcow2"
export IMAGEURL="https://cloud.centos.org/centos/9-stream/x86_64/images/CentOS-Stream-GenericCloud-9-20221101.0.x86_64.qcow2"
export STORAGE="ceph_pool"
export VMNAME="template-CentOS-9"
export VMID=9002
export CPU="host"
export VMMEM=2048
export VM_NETWORK="--net0 virtio,bridge=vmbr0"

if [ ! -f "${IMAGENAME}" ]; then
wget -O ${IMAGENAME} --continue ${IMAGEURL}/${IMAGENAME}
fi
qm create ${VMID} --name ${VMNAME} --memory ${VMMEM} ${VM_NETWORK} &&
qm importdisk ${VMID} ${IMAGENAME} ${STORAGE} &&
qm set ${VMID} --scsihw virtio-scsi-pci --virtio0 ${STORAGE}:vm-${VMID}-disk-0 &&
qm set ${VMID} --ide2 ${STORAGE}:cloudinit &&
qm set ${VMID} --boot c --bootdisk virtio0 &&
qm set ${VMID} -onboot 1 &&
qm set ${VMID} --agent enabled=1 &&
qm set ${VMID} --cpu "${CPU}" &&
qm set ${VMID} --serial0 socket --vga serial0 &&
qm template ${VMID} &&
echo "TEMPLATE ${VMNAME} successfully created!"
```
Даем права на исполнение и запускаем создание образа
```bash
chmod +x ./template-ubuntu22.sh && sh ./template-ubuntu22.sh
chmod +x ./template-centos9.sh && sh ./template-centos9.sh
```
Образ готов

Скрипт для Debian 11 Stream ./template-debian.sh
```bash
vim ./template-debian11.sh
```
```bash
#!/bin/bash

# Download and create Debian 11 Cloud template for Proxmox 

export IMAGENAME="debian-11-generic-amd64.qcow2"
export IMAGEURL="https://cloud.debian.org/images/cloud/bullseye/latest/debian-11-generic-amd64.qcow2"
export STORAGE="ceph_pool"
export VMNAME="template-Debian-11"
export VMID=9003
export CPU="host"
export VMMEM=2048
export VM_NETWORK="--net0 virtio,bridge=vmbr0"

if [ ! -f "${IMAGENAME}" ]; then
wget -O ${IMAGENAME} --continue ${IMAGEURL}/${IMAGENAME}
fi
qm create ${VMID} --name ${VMNAME} --memory ${VMMEM} ${VM_NETWORK} &&
qm importdisk ${VMID} ${IMAGENAME} ${STORAGE} &&
qm set ${VMID} --scsihw virtio-scsi-pci --virtio0 ${STORAGE}:vm-${VMID}-disk-0 &&
qm set ${VMID} --ide2 ${STORAGE}:cloudinit &&
qm set ${VMID} --boot c --bootdisk virtio0 &&
qm set ${VMID} -onboot 1 &&
qm set ${VMID} --agent enabled=1 &&
qm set ${VMID} --cpu "${CPU}" &&
qm set ${VMID} --serial0 socket --vga serial0 &&
qm template ${VMID} &&
echo "TEMPLATE ${VMNAME} successfully created!"
```
Даем права на исполнение и запускаем создание образа
```bash
chmod +x ./template-ubuntu22.sh && sh ./template-ubuntu22.sh
chmod +x ./template-centos9.sh && sh ./template-centos9.sh
```
Образ готов

# добавим снипет для запуска quemu-agent
```bash
vim /mnt/pve/storage/snippets/vendor.yml
```
```bash
#cloud-config
package_upgrade: true
packages:
  - qemu-guest-agent
runcmd:
- systemctl start qemu-guest-agent
```

# Настройка Terraform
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
  backend "http" {
  }
  required_providers {
    proxmox = {
      source  = "telmate/proxmox"
      version = ">=2.9.11"
    }
  }
}

provider "vault" {
  address         = "https://vault_address"
  skip_tls_verify = true
  token           = var.vault_token
}
provider "proxmox" {
  pm_tls_insecure = true
  pm_api_url      = "https://ip_address:8006/api2/json"
  pm_user         = data.vault_generic_secret.data_name.data["vault_valie"]
  pm_password     = data.vault_generic_secret.data_name.data["vault_valie"]
  pm_otp          = ""
}

resource "proxmox_vm_qemu" "server1" {
  name        = "server1"
  target_node = "pve1"
  clone       = "ubuntu-2004-cloudinit-template"
  os_type     = "cloud-init"
  #Settings
  onboot = true
  boot   = "order=virtio0"
  agent  = 1
  # Hardware
  cores   = 4
  sockets = 1
  cpu     = "kvm64"
  memory  = 4096
  scsihw  = "virtio-scsi-pci"
  disk {
    size    = "15G"
    storage = "ceph_pool"
    type    = "virtio"
  }
  network {
    bridge = "vmbr0"
    model  = "virtio"
    tag    = "33"
  }

  lifecycle {
    ignore_changes = [
      ipconfig0
    ]
  }
  #cloudint
  ciuser     = data.vault_generic_secret.otrs-arenda.data["ssh_user"]
  cipassword = data.vault_generic_secret.otrs-arenda.data["ssh_pass"]
  nameserver = "77.88.8.88 77.88.8.3"
  sshkeys    = <<-EOT
ssh-rsa ldsjfnsdlfjh......
    EOT
  ipconfig0  = "ip=192.168.150.55/24,gw=192.168.150.1"
}
```

Создаем файл data.tf
```
data "vault_generic_secret" "data_name" {
  path = "kv/servers/proxmox"
}
```

Создаем variables.tf
```bash
variable "vault_token" {
  description = "proxmox admin token"
  type        = string
  sensitive   = true
}
```
Создаем variables.auto
```bash
vault_token = "hvs.tAESakskdjfgukdfnbvjssdfsdf"
```
Создаем outputs.tf
```bash
output "vm_id" {
  value = proxmox_vm_qemu.otrs-arenda-staging.vmid
}

output "vm_name" {
  value = proxmox_vm_qemu.otrs-arenda-staging.name
}

output "vm_ip" {
  value = proxmox_vm_qemu.otrs-arenda-staging.ipconfig0
}
```


### Gitlab

Запускаем gitlab в docker контейнере с помощью docker-compose
Установим докер
[Установка docker](https://docs.docker.com/engine/install/)
Установим docker-compose (наже представлено 2 способа)
[Установка Docker-compose через plugin](https://docs.docker.com/compose/install/linux/)
 [Установка Docker-compose](https://docs.docker.com/compose/install/other/)
 Создаем docker-compose.yml с содержанием
 ```bash
 version: '3.6'
services:
  web:
    image: 'gitlab/gitlab-ce:latest'
    restart: always
    hostname: 'gitlab.example.com'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'https://gitlab.example.com'
        # Add any other gitlab.rb configuration here, each on its own line
    ports:
      - '80:80'
      - '443:443'
      - '22:22'
    volumes:
      - '$GITLAB_HOME/config:/etc/gitlab'
      - '$GITLAB_HOME/logs:/var/log/gitlab'
      - '$GITLAB_HOME/data:/var/opt/gitlab'
    shm_size: '256m'
 ```
 
 ### Vault

Запускаем vault в docker контейнере 
Создаем docker-compose.yml с содержанием
 ```bash

 ```
