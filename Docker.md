## Установка Docker и Docker Compose

### Raspberry PI
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
rm get-docker.sh
sudo usermod -aG docker ${USER}
docker version
docker compose version
```

## Команды
```bash
#очистка всех остановленных контейнеров
docker container prune 
```