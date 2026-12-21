# Домашнее задание к занятию «Оркестрация группой Docker-контейнеров на примере Docker Compose» - `Леонов Алексей`

---

## Задание 1. Установка Docker и Docker Compose, сборка и отправка образа

### Установка

Установлены docker-ce, docker-ce-cli, docker-compose на РЕД ОС 8, сервис запущен, пользователь admin добавлен в группу docker.

dnf install docker-ce docker-ce-cli docker-compose -y

systemctl enable docker --now

usermod -aG docker admin

### Образ nginx:1.29.0 и Dockerfile

Скачан образ nginx:1.29.0, создан каталог custom-nginx с файлами index.html и Dockerfile.

FROM nginx:1.29.0

COPY index.html /usr/share/nginx/html/index.html

### Сборка образа

Образ собран с тегом 1.0.0.

docker build -t custom-nginx:1.0.0 .

### Отправка в Docker Hub

Образ отмечен тегом и отправлен в публичный репозиторий custom-nginx.

docker tag custom-nginx:1.0.0 ice017/custom-nginx:1.0.0

docker push ice017/custom-nginx:1.0.0


Ссылка на репозиторий: https://hub.docker.com/repository/docker/ice017/custom-nginx/general


## Задание 2. Запуск и проверка контейнера

### Запуск контейнера
docker run -d --name "Leonov_Aleksey-custom-nginx-t2" -p 127.0.0.1:8080:80 custom-nginx:1.0.0

![screenshot 2_1](img/2_1.png)

### Переименование контейнера

docker rename "Leonov_Aleksey-custom-nginx-t2" custom-nginx-t2

![screenshot 2_2](img/2_2.png)

### Проверочная команда

date +"%d-%m-%Y %T.%N %Z" ; sleep 0.150 ; docker ps ; ss -tlpn | grep 127.0.0.1:8080 ; docker logs custom-nginx-t2 -n1 ; docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html

![screenshot 2_3](img/2_3.png)

### Проверка доступности страницы

curl http://127.0.0.1:8080

![screenshot 2_4](img/2_4.png)
