[Шпаргалка с командами Docker](https://habr.com/ru/companies/flant/articles/336654/)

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
### Старт
```bash
docker run [-d] [--name ИМЯ] [--device Устройства] [--restart always] [-v /local/vol:/docker/vol] ОБРАЗ 
```
### Удаление
```bash
#очистка всех остановленных контейнеров
docker container prune 
```
### Выполнение / обмен с хостом
```bash
docker execute -it КОНТЕЙНЕР /bin/bash
#прямое копирование
docker cp КОНТЕЙНЕР:/container/volume/file.ext /host/volume/ #обратно тоже работает
```
