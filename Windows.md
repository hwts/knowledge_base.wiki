## Shadow copy
Включаем защиту системы на нужных дисках Windows PowerShell от Администратора

1. включения защиты 
```basg
enable-computerrestore -drive "d:\"
```
2. Выбор диска с указанием размера
```bash
vssadmin resize shadowstorage /on=d: /for=d: /maxsize=10%
```

В планировщике создаем задачу 
Example
```bash
wmic shadowcopy call create Volume=D:\
```