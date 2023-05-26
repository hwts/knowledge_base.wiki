### конвертируем multiline в singleline
awk '$1=$1' ORS='\\n' FILE_NAME

### fast and simple web server
python3 -m http.server --bind YOUR_IP 9000