Заметки по git

* [Базовые настройки](https://github.com/hwts/knowledge_base/wiki/Git#first-steps)
* [Базовые команды git](https://github.com/hwts/knowledge_base/wiki/Git#basic-git-commands) 
* [Работа в git](https://github.com/hwts/knowledge_base/wiki/Git#work-in-git) 
* [Push](https://github.com/hwts/knowledge_base/wiki/Git#push) 
* [Pull](https://github.com/hwts/knowledge_base/wiki/Git#pull) 


# First steps

Cоздание ssh ключей для комфортного и безопасного подключения.
```bash
mkdir ~/.ssh;
ssh-keygen -f  ~/.ssh/key_name
```	
Создание конфиг файла для работы с множеством репозиторий Git через ssh:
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

Создание базы git:
```bash
git init .
```

Примеры:

`git init .` - ссоздает базу гит в текущей директории

`git init ~/test` -  создает базу гит в директории /home/username/test

# Work in git

Добавление изменений в git

```bash
git add
```

Примеры:

`git add .` - Добаление изменений в текущей директории, рекурсивно 

`git add ~/test/` - Добавление именений в директории test 

Создание коммита

```bash
git commit
```

Примеры:

`git commit -m "My first commit"` - Создает коммит с именем "My first commit"

# Push

Отправка на удаленный репозиторий Github

```bash
git push
```

Примеры:

`git push --all` - отправка всех branch


`git push origin master` - отправка branch с именем master

# Pull

Получение изменений с удаленного git репозитория

```bash
git pull
```

Примеры:

`git pull` - Получение текущего branch

`git pull origin test` - Получение branch с именем test


