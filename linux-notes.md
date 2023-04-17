### конвертируем multiline в singleline
awk '$1=$1' ORS='\\n' FILE_NAME