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




[HAPROXY + LETSENCRYPT](https://kevinbentlage.nl/blog/lets-encrypt-with-haproxy/)
