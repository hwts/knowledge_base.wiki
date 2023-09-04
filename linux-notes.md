### конвертируем multiline в singleline
awk '$1=$1' ORS='\\n' FILE_NAME

### fast and simple web server
python3 -m http.server --bind YOUR_IP 9000

### grub root login

- Во время загрузки сестемы жмем Esс
- Выбираем версию ядра и нажимаем E
- редактируем настройки загрузки grub добавляя в конец строчки c "linux" "rw init=/bin/bash"
- жмем F10 и загружаемся в систему 

### вставляем многострочный текст из CLI в файл
```bash
cat > $FILE_NAME << 'EOF'
#example-config
example text
EOF
```
### Поверка открыт ли порт
```
apt install netcat
```
```
nc -zv 192.168.1.15 22
```
```
nc -zvu 192.168.1.15 53
```
