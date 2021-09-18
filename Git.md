Заметки по git

* [First steps](https://github.com/hwts/knowledge_base/wiki/Git#first-steps)
* [Work in git](https://github.com/hwts/knowledge_base/wiki/Git#work-in-git) 
* [Push](https://github.com/hwts/knowledge_base/wiki/Git#push) 
* [Pull](https://github.com/hwts/knowledge_base/wiki/Git#pull) 
* [Work in branch](https://github.com/hwts/knowledge_base/wiki/Git#work-in-branch) 
* [gitignore](https://github.com/hwts/knowledge_base/wiki/Git#gitignore) 
* [Commit working](https://github.com/hwts/knowledge_base/wiki/Git#commit-working) 
* [Remove all commits](https://github.com/hwts/knowledge_base/wiki/Git#remove-all-commits) 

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

# gitignore

Файл .gitignore необходим для добавления файлов-исключений

Пример файла .gitignore:

```
# archive files
*.gz 
*.tar
*.zstd
*.bz2
./testfile.sh

# dir
logs/
password/
```
# Work in branch

Переключение между branch:

```
git checkout branch_name
```

Примеры:

`git checkout test` - Переключиться на branch с именем test:

`git checkout -b test` - Создать и переключиться на branch с именем test:

`git push -d remote_name branch_name` - Удаление branch из репозитория

`git push -d origin branch_name`

`git branch -d branch_name` - Удаление локальных branch

 `git branch -D branch_name`

# Remove all commits

Удаление папки .git может вызвать проблемы в вашем репозитории git. Если вы хотите удалить всю историю коммитов, но сохранить код в его текущем состоянии следуйте следующим шагам:

Checkout
```
git checkout --orphan latest_branch
```
Add all the files
```
git add -A
```
Commit the changes
```
git commit -am "commit message"
```
Delete the branch
```
git branch -D main
```
Rename the current branch to main
```
git branch -m main
```
Finally, force update your repository
```
git push -f origin main
```

# Commit working
