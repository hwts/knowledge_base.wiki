Заметки по git

*  | Jump to: || [Первоначальная настройка](https://github.com/hwts/knowledge_base/wiki/Git#Первоначальная_настройка) | | :--- |
* [Базовые команды git](https://github.com/hwts/knowledge_base/wiki/Git#Базовые_команды_git)
* [Работа с ветками branch]()
* [Работа с удаленными repo]()
* [.gitignore]()

[Переключение между коммитами]()
Git checkout commit



# Первоначальная_настройка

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

# Базовые_команды_git