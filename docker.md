# Docker заметки

Мониторинг ресурсов Docker
```
docker ps -q | xargs  docker stats --no-stream
```