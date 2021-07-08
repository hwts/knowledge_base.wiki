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




[HAPROXY + LETSENCRYPT](https://kevinbentlage.nl/blog/lets-encrypt-with-haproxy/)
