# Базовая настройка HAPROXY

# Ubuntu 20.04

Добавляем репозиторий

```bash
apt-get install --no-install-recommends software-properties-common
add-apt-repository ppa:vbernat/haproxy-2.4
```

Устанавливаем haproxy 2.4

```bash
apt-get install haproxy=2.4.\*
```

Пример с балансировкой roundrobin

```
# Frontend configuration for HTTP
frontend frontend-http
    bind :80
    mode http
    default_backend backend-web

backend backend-web
    balance roundrobin
    mode http
    server web01 10.0.0.1:80 check inter 1s
    server web02 10.0.0.2:80 check inter 1s
    
```




[HAPROXY + LETSENCRYPT](https://kevinbentlage.nl/blog/lets-encrypt-with-haproxy/)
