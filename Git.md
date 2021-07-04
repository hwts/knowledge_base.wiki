Заметки по git

# Первоначальная настройка

Cоздание ssh ключей для комфортного и безопасного подключения.
```bash
mkdir ~/.ssh;
ssh-keygen -f  ~/.ssh/key_name
```	
Создание конфиг файла для работы с GitHub через ssh:
```bash
vim ~/.ssh/config
```
```
host github.com
 HostName github.com
 IdentityFile ~/.ssh/private_key
 User git
```

Настройка имени и почты для отображения в коммитах:
```bash
git config --global user.name "Matyukh Dmitriy"
git config --global user.email "email@domain.com"
```