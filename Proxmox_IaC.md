# IaC Proxmox

С чем будем работать:
- Proxmox
- terraform

## Proxmox install
Устанавливаем Proxmox
- [Установка Proxmox](https://www.proxmox.com/en/proxmox-ve/get-started)

Создаем пользователя terraform-prov и назначаем еме права доступа
```bash
pveum role add TerraformProv -privs "VM.Allocate VM.Clone VM.Config.CDROM VM.Config.CPU VM.Config.Cloudinit VM.Config.Disk VM.Config.HWType VM.Config.Memory VM.Config.Network VM.Config.Options VM.Monitor VM.Audit VM.PowerMgmt Datastore.AllocateSpace Datastore.Audit"
pveum user add terraform-prov@pve --password <password>
pveum aclmod / -user terraform-prov@pve -role TerraformProv
```

Создадим образ с помощью packer
Устанавливаем packer
- [Установка packer](https://developer.hashicorp.com/packer/downloads)

Скачиваем iso образ ubuntu2204 и загружаем его в хранилище

Создаем конфиг образа
```bash
mkdir -p ./packer/ vim ./packer/ubuntu2204.json
```
Содержание ubuntu2204.json
```bash
{
  "builders": [
    {
      "type": "proxmox",
      "proxmox_url": "https://your-proxmox-server.example.com:8006",
      "proxmox_user": "your-username@pve",
      "proxmox_password": "your-password",
      "node": "your-node-name",
      "vm_name": "ubuntu-template",
      "iso_file": "local:iso/ubuntu-20.04.3-live-server-amd64.iso",
      "boot_command": [
        "<esc><wait>",
        "install auto=true netcfg/get_hostname={{ .Name }} console-setup/ask_detect=false ",
        "keyboard-configuration/layoutcode=us ",
        "preseed/url=http://{{ .HTTPIP }}:{{ .HTTPPort }}/preseed.cfg ",
        "<enter>"
      ],
      "http_directory": "http",
      "shutdown_command": "echo 'your-password' | sudo -S shutdown -P now",
      "ssh_username": "your-username",
      "ssh_password": "your-password",
      "ssh_timeout": "30m",
      "unmount_iso": true
    }
  ],
  "provisioners": [
    {
      "type": "shell",
      "inline": [
        "sudo apt-get update",
        "sudo apt-get upgrade -y",
        "sudo apt-get install -y your-desired-packages"
      ]
    }
  ]
}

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
export IMAGEURL="https://cloud.centos.org/centos/9-stream/x86_64/images/"
export STORAGE="local-btrfs"
export VMNAME="template-CentOS-9"
export VMID=701
export CPU="host"
export VMMEM=2048
export VM_NETWORK="--net0 virtio,bridge=vmbr0"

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
Образ готов

Скрипт для Debian 11./template-debian.sh
```bash
vim ./template-debian11.sh
```
```bash
#!/bin/bash

# Download and create Debian 11 Cloud template for Proxmox 

export IMAGENAME="debian-11-generic-amd64.qcow2"
export IMAGEURL="https://cloud.debian.org/images/cloud/bullseye/latest/"
export STORAGE="local-btrfs"
export VMNAME="template-Debian-11"
export VMID=702
export CPU="host"
export VMMEM=2048
export VM_NETWORK="--net0 virtio,bridge=vmbr0"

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
Даем права на исполнение и запускаем создание образа
```bash
chmod +x ./template-ubuntu22.sh && sh ./template-ubuntu22.sh
chmod +x ./template-debian11.sh && sh ./template-debian11.sh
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



