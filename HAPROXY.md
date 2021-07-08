# Базовая настройка HAPROXY

# Ubuntu 20.04

Добавляем репозиторий и устанавливаем haproxy 2.4

```bash
apt-get install --no-install-recommends software-properties-common
add-apt-repository ppa:vbernat/haproxy-2.4
sudo apt-get install haproxy=2.4.\*
```

Пример с простой балансировки:

```bash
sudo vim /etc/haproxy/haproxy.cfg
```

```
# Frontend configuration for HTTP
frontend frontend-http
    bind :80
    mode http
    default_backend backend-web

backend backend-web
    balance roundrobin
    mode http
    server web01 10.0.0.1:80
    server web02 10.0.0.2:80
    
```

Пример с сертификатом let'sencrypt

```
# Frontend configuration for HTTP
# Only listens on port 80 (IPv4 and IPv6)
frontend frontend-http
    bind :80
    bind :::80
    mode http
    # ACL for detecting Let's Encrypt validtion requests
    acl is_certbot path_beg /.well-known/acme-challenge/
    use_backend backend-certbot if is_certbot
    default_backend backend-web
# Frontend configuration for HTTPS
# Only listens on port 443 (IPv4 and IPv6)
frontend frontend-https
    bind :443 ssl crt /etc/haproxy/ssl/
    bind :::443 ssl crt /etc/haproxy/ssl/
    mode http
    # ACL for detecting Let's Encrypt validtion requests
    acl is_certbot path_beg /.well-known/acme-challenge/ 
    use_backend backend-certbot if is_certbot
    default_backend backend-web
# Default backend
# Contains your backend webservers
backend backend-web
    balance roundrobin
    mode http
    server web01 10.0.0.1:80
    server web02 10.0.0.2:80
# Certbot backend
# Contains certbot stand-alone webserver
backend backend-certbot
    mode http
    server certbot 127.0.0.1:8888
```

Для применения изменений необходимо перезагрузить демон haproxy:

```bash
sudo sustemctl restart haproxy.service
```

# Запрос сертификата let'sencrypt

```bash
sudo add-apt-repository -y ppa:certbot/certbot
sudo apt update
sudo apt install certbot -y
```

Пример конфигурации сертификатом let'sencrypt

```
# Frontend configuration for HTTP
# Only listens on port 80 (IPv4 and IPv6)
frontend frontend-http
    bind :80
    bind :::80
    mode http
    # ACL for detecting Let's Encrypt validtion requests
    acl is_certbot path_beg /.well-known/acme-challenge/
    use_backend backend-certbot if is_certbot
    default_backend backend-web
# Frontend configuration for HTTPS
# Only listens on port 443 (IPv4 and IPv6)
frontend frontend-https
    bind :443 ssl crt /etc/haproxy/ssl/
    bind :::443 ssl crt /etc/haproxy/ssl/
    mode http
    # ACL for detecting Let's Encrypt validtion requests
    acl is_certbot path_beg /.well-known/acme-challenge/ 
    use_backend backend-certbot if is_certbot
    default_backend backend-web
# Default backend
# Contains your backend webservers
backend backend-web
    balance roundrobin
    mode http
    server web01 10.0.0.1:80
    server web02 10.0.0.2:80
# Certbot backend
# Contains certbot stand-alone webserver
backend backend-certbot
    mode http
    server certbot 127.0.0.1:8888
```

Запрашиваем сертификат:

```bash
certbot certonly --standalone --preferred-challenges http --http-01-address 127.0.0.1 --http-01-port 8888 -d mydomain.com --email me@mydomain.com --agree-tos --non-interactive
```

Создаем скрипт для объединения сертификатов в один файл:

```bash
sudo vim /etc/haproxy/prepareLetsEncryptCertificates.sh
```

```bash
#!/bin/bash

CERTIFICATE=`basename $CERTIFICATE`
for CERTIFICATE in `find /etc/letsencrypt/live/* -type d`;
do
cat /etc/letsencrypt/live/$CERTIFICATE/fullchain.pem /etc/letsencrypt/live/$CERTIFICATE/privkey.pem > /etc/haproxy/ssl/$CERTIFICATE.pem
done
```
Делаем файл исполняемым:

```bash
chmod +x /etc/haproxy/prepareLetsEncryptCertificates.sh
```

Создаем скрипт для автоматического продления сертификата:

```bash
sudo vim /etc/haproxy/renewLetsEncryptCertificates.sh
```

```bash
#!/bin/bash
certbot renew --standalone --preferred-challenges http --http-01-address 127.0.0.1 --http-01-port 8888 --post-hook "/etc/haproxy/prepareLetsEncryptCertificates.sh && systemctl reload haproxy.service" --quiet
```
Делаем файл исполняемым:
```bash
sudo chmod +x /etc/haproxy/renewLetsEncryptCertificates.sh
```


Добавляем задание в планировщик

```bash
sudo crontab -e

```
0 0 * * * /bin/sh /etc/haproxy/renewLetsEncryptCertificates.sh
```

[HAPROXY + LETSENCRYPT](https://kevinbentlage.nl/blog/lets-encrypt-with-haproxy/)
