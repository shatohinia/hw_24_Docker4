# Шаг 2: Базовый образ Ubuntu 20.04
FROM ubuntu:20.04

# Шаг 3: Установка зависимостей (nginx, curl) и создание папки
# Флаг DEBIAN_FRONTEND=noninteractive нужен, чтобы Ubuntu не просила вводить таймзону при установке
RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y nginx curl && \
    mkdir -p /app/static

# Шаг 4: Копирование файла конфигурации Nginx
# Мы кладем наш конфиг поверх стандартного конфига Nginx
COPY nginx.conf /etc/nginx/nginx.conf

# Шаг 5: Копирование статических файлов
COPY app/static/ /app/static/

# Шаг 6: Открытие порта 8080
EXPOSE 8080

# Шаг 7: Запуск Nginx с нашим конфигом
# Флаг "daemon off;" обязателен в Docker, иначе контейнер сразу закроется
CMD ["nginx", "-c", "/etc/nginx/nginx.conf", "-g", "daemon off;"]
