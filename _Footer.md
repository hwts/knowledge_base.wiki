# tmpfs для postgres

* Тюнинг tmpfs(fstab)

Создаем директорию и назначаем права:
```
mkdir /var/lib/pgsql_stats_tmp \
chmod 777 /var/lib/pgsql_stats_tmp \
chmod +t /var/lib/pgsql_stats_tmp
```
Добовляем в/etc/fstab
```
tmpfs /var/lib/pgsql_stats_tmp tmpfs size=2G,uid=postgres,gid=postgres 0 0 \
mount /var/lib/pgsql_stats_tmp \
```
Меняем конфиг postgresql.conf
```
stats_temp_directory = /var/lib/pgsql_stats_tmp
```
Применяем настройке в psql
```
pg_ctl -D postgres_data_dir reload
```
* Тюнинг tmpfs(systemd unit)

Создаем файл
/etc/systemd/system/tmpfs_postgres.service
```
[Unit]
Description=Mount tmpfs for postgres

[Service]
ExecStart=/bin/mount -o size=2048m tmpfs /var/lib/pgsql_stats_tmp -t tmpfs 
Type=oneshot
RemainAfterExit=no

[Install]
WantedBy=multi-user.target
```

```
systemctl enable tmpfs_postgres.service
```