### отключение dhcp client на debian 11 generic cloud
Rоментируем строчку в файле /etc/network/cloud-interfaces-template
```
sudo sed -i '/^iface \$INTERFACE inet dhcp/ s/^/#/' /etc/network/cloud-interfaces-template
```