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

Скрипт склейки mp4 и отправки результата в telegramm
```
#!/bin/bash

## Устанавливаем дату для формирования видео
VIDEO_DATE="2023-04-23"

# Устанавливаем имя директории с видеофайлами
VIDEOS_DIR="/mnt/video/zoneminder/events/kabinet-1/${VIDEO_DATE}/"

# Устанавливаем имя итогового видеофайла
VIDEO_NAME="${VIDEO_DATE}-video.mp4"

# Создаем файл списка
find "${VIDEOS_DIR}" -type f -name '*.mp4' | sort | while read filename; do printf "file '%s'\n" "$filename"; done > list.txt

# Объединяем видеофайлы в один файл
ffmpeg -f concat -safe 0 -i list.txt -c copy "${VIDEO_NAME}"

## Отправляем видеофайл в Telegram
#BOT_TOKEN=""
#CHAT_ID=""
#curl -F chat_id="${CHAT_ID}" -F video="@${VIDEO_NAME}" "https://api.telegram.org/bot${BOT_TOKEN}/sendVideo"
#
## Удаляем файл списка и итоговый видеофайл
rm list.txt
#rm "${VIDEO_NAME}"
```