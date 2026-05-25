   # Задание 1: Создание Dockerfile для приложения веб-сервера
## 1. Создаем локальную папку для статики и HTML-файл:
 - mkdir -p app/static
 - nano app/static/index.html
## 1.1 Создаем конфигурационный файл Nginx:
 - vim nginx.conf
## 1.2 Создаем файл Dockerfile:
 - vim Dockerfile
## 1.3 Сборка и проверка
 - sudo docker build -t my-custom-nginx .
 - sudo docker run -d --name hw24-nginx -p 8080:8080 my-custom-nginx
 - curl http://localhost:8080
### Команды для траблшутинга
 - sudo docker ps -a
 - sudo docker logs hw24-nginx
 - sudo ss -tulpn | grep 80
 - sudo systemctl stop nginx
 - sudo docker stop $(sudo docker ps -q)
 - sudo docker-compose down
   # Задание 2 – развертывание приложения с помощью Docker-compose
## 2.Создаем файл с секретами (.env)
 - vim .env
## 2.1 Создаем  папку для сайта и простой HTML-файл:
 - mkdir html
 - nano html/index.html
## 2.2 Создаем локальный файл конфигурации Nginx:
 - vim default.conf
## 2.3 Создаем docker-compose.yml
 - vim docker-compose.yml
 - sudo docker-compose config (проверка)
 - sudo docker-compose up -d
 - curl http://localhost
