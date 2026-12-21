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
