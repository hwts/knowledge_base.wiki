## Скрипт для конвертации jpg в mpg4
```bash
#!/bin/bash

# Устанавливаем путь к папке с изображениями
IMAGES_DIR="/mnt/video/zoneminder/events/kabinet-1/2023-03-26/"

# Устанавливаем имя итогового видеофайла
VIDEO_NAME="output.mp4"

# Устанавливаем диапазон директорий
START_DIR=8600
END_DIR=8800

# Устанавливаем скорость воспроизведения (число кадров в секунду)
FPS=15

# Создаем файл списка
FILE_LIST=$(for i in $(seq $START_DIR $END_DIR); do find "${IMAGES_DIR}${i}/" -type f -name '*-capture.jpg' | sort; done)
printf "file '%s'\n" $FILE_LIST > list.txt

# Создаем видеофайл из изображений
ffmpeg -r $FPS -f concat -safe 0 -i list.txt -c:v libx264 -r 30 -pix_fmt yuv420p "${VIDEO_NAME}"
```