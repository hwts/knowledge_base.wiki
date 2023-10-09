### Graylog notes
full remove mongodb
```
sudo sh -c "apt-get remove mongodb-org --purge -y && apt-get autoremove -y && rm -rf  /var/lib/mongodb && rm /etc/mongod.conf"
```