## Shadow copy
Включаем защиту системы на нужных дисках

* Win+R - SystemPropertiesAdvanced.exe 
* Защита системы - Выбираем нужные диски и определяем кусок диска для хранения данных.


Example
```bash
wmic shadowcopy call create Volume=D:\
```