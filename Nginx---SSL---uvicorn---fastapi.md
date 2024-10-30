# **Для того чтобы запустить FastAPI сервер на порту 8000 через Uvicorn и настроить редирект на SSL с помощью Nginx, следуйте этим инструкциям:**

## # 1. Запуск FastAPI приложения с помощью Uvicorn:
Убедитесь, что у вас установлен FastAPI и Uvicorn. Если еще не установлено, выполните:

`apt install python3-pip -y`

`pip install fastapi uvicorn -y`

Запустите FastAPI приложение:

Bash

`uvicorn main:app --host 0.0.0.0 --port 8000`

Здесь main:app предполагает, что ваш файл называется main.py и содержит объект app из FastAPI.

## # 2. Настройка Nginx для поддержки SSL и редиректа:

Установка Nginx:

Bash

sudo apt update
sudo apt install nginx

Получение SSL-сертификата с помощью Certbot:

Установите Certbot и настройте сертификаты:

Bash

sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d ваш_домен -d www.ваш_домен

Следуйте инструкциям для завершения получения сертификата.

Настройка Nginx для редиректа и прокси:

Откройте файл конфигурации /etc/nginx/sites-available/ваш_сайт

**ВНИМАНИЕ**! Cert-Bot самостоятетельновносит настройки в эти конфиги, поэтому применить параметры удалось, только прописав их в /etc/nginx/sites-available/default:

Bash

`sudo nano /etc/nginx/sites-available/ваш_сайт`

Добавьте следующие настройки:

plaintext

server {
    listen 80;
    server_name ваш_домен www.ваш_домен;

    # Перенаправление HTTP на HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name ваш_домен www.ваш_домен;

    ssl_certificate /etc/letsencrypt/live/ваш_домен/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/ваш_домен/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8000;  # Прокси-передача на порт 8000, где работает Uvicorn
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

Активируйте сайт и перезапустите Nginx:

Создайте символическую ссылку для настройки (может не понадобится, если ранее редактировался файл default:

Bash

sudo ln -s /etc/nginx/sites-available/ваш_сайт /etc/nginx/sites-enabled/

Перезапустите Nginx для применения настроек:

Bash

sudo systemctl restart nginx

После выполнения этих шагов ваше FastAPI приложение будет работать на порту 8000 и обрабатываться Nginx с редиректом на HTTPS.

## 3. Установка и настройка UFW:

`sudo apt install ufw`

`ufw allow 80`

`ufw allow 22`

`ufw allow 443`

`ufw enable`

