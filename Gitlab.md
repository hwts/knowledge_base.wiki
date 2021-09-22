# Создание и передача токена для доступа к репозиториям gitlab

Создание токена gitlab:

Project_name > Settings > Repository > Deploy tokens
Указать name,username и задать права

Перевод username:password в токен осуществляется через base64:
```
echo -n "username:password" | base64
```
