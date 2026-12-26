# Домашнее задание к занятию «Оркестрация группой Docker-контейнеров на примере Docker Compose» - `Леонов Алексей`

---

## Задача 1. Установка Docker и Docker Compose, сборка и отправка образа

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


## Задача 2. Запуск и проверка контейнера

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

## Задание 3. Подключение к контейнеру, изменение конфигурации и устранение неполадок

### 1. Подключение к стандартным потокам ввода-вывода контейнера docker
attach custom-nginx-t2

![screenshot 3_1](img/3_1.png)

Команда docker attach подключает локальный стандартный ввод, вывод и поток ошибок к запущенному контейнеру.

### 2. Нажатие Ctrl+C и объяснение остановки контейнера

![screenshot 3_2](img/3_2.png)

После нажатия Ctrl+C контейнер останавливается. Причина: docker attach по умолчанию пересылает сигнал SIGINT (генерируемый Ctrl+C) процессу внутри контейнера. Процесс nginx, запущенный как PID 1 внутри контейнера, получает этот сигнал и завершается, что приводит к остановке контейнера.

### 3. Просмотр состояния контейнера

docker ps -a

![screenshot 3_3](img/3_3.png)

В выводе можно увидеть, что статус custom-nginx-t2 изменился на Exited, что подтверждает остановку контейнера.

### 4. Перезапуск контейнера

docker start custom-nginx-t2

![screenshot 3_4](img/3_4.png)

### 5. Вход в интерактивный терминал контейнера

docker exec -it custom-nginx-t2 bash

![screenshot 3_5](img/3_5.png)

### 6. Редактирование файла конфигурации nginx

apt-get update && apt-get install -y nano

nano /etc/nginx/conf.d/default.conf

![screenshot 3_6](img/3_6.png)

### 7. Перезагрузка nginx и внутренняя проверка

nginx -s reload
curl http://127.0.0.1:80 ; curl http://127.0.0.1:81

![screenshot 3_7](img/3_7.png)

curl http://127.0.0.1:80 не получает ответа (nginx больше не прослушивает порт 80), curl http://127.0.0.1:81 возвращает содержимое страницы.

### 8. Выход из контейнера

exit

### 9. Проверка состояния портов на хосте и объяснение проблемы

ss -tlpn | grep 127.0.0.1:8080
docker port custom-nginx-t2
curl http://127.0.0.1:8080

![screenshot 3_9](img/3_9.png)

 при запуске контейнера было настроено сопоставление портов -p 127.0.0.1:8080:80, то есть трафик с хоста на порт 8080 перенаправляется на порт 80 контейнера. Однако внутри контейнера порт прослушивания nginx был изменён на 81, поэтому трафик, перенаправленный на порт 80, не может достичь nginx, и curl http://127.0.0.1:8080 не получает ответа. Порт 8080 на хосте всё ещё прослушивается (docker-proxy), но внутренний целевой порт контейнера не соответствует.

 ### 10. Удаление запущенного контейнера (без остановки)

 docker rm -f custom-nginx-t2

![screenshot 3_10](img/3_10.png)

 Параметр -f (force) позволяет принудительно удалить запущенный контейнер без предварительной остановки.


 ## Задача 4. Обмен данными между контейнерами через volume

 ### Запуск первого контейнера (centos)

 docker run -d --name centos-vol -v $(pwd):/data centos:7 tail -f /dev/null

![screenshot 4_1](img/4_1.png)

 ### Запуск второго контейнера (debian)

 docker run -d --name debian-vol -v $(pwd):/data debian:latest tail -f /dev/null

![screenshot 4_2](img/4_2.png)

### Создание файла в первом контейнере

docker exec centos-vol sh -c 'echo "Hello from CentOS container" > /data/from-centos.txt'

### Создание файла на хостовой машине

echo "Hello from host" > host-file.txt

### Просмотр содержимого во втором контейнере

docker exec debian-vol ls -la /data
docker exec debian-vol cat /data/from-centos.txt
docker exec debian-vol cat /data/host-file.txt

![screenshot 4_3](img/4_3.png)









