# Тюнинг tmpfs

Монтируем tmpfs:
,,
mkdir /var/lib/pgsql_stats_tmp
chmod 777 /var/lib/pgsql_stats_tmp
chmod +t /var/lib/pgsql_stats_tmp
tmpfs /var/lib/pgsql_stats_tmp tmpfs size=2G,uid=postgres,gid=postgres 0 0
mount /var/lib/pgsql_stats_tmp
,,
Меняем конфиг postgresql.conf:
,,
stats_temp_directory = /var/lib/pgsql_stats_tmp
pg_ctl -D postgres_data_dir reload
,,