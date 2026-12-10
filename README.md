# Kittygram

[![Main Kittygram workflow](https://github.com/Nergal-19/kittygram_final/actions/workflows/main.yml/badge.svg)](https://github.com/Nergal-19/kittygram_final/actions/workflows/main.yml)

## Описание проекта

Kittygram — веб-приложение для публикации фотографий котов и информации о них. Проект позволяет пользователям добавлять записи о своих питомцах, просматривать опубликованные фотографии и знакомиться с другими котами.

## Функциональность

- Регистрация и авторизация пользователей.
- Добавление информации о котах в виде достижений и выбора окраски питомца.
- Загрузка фотографий котов.
- Просмотр опубликованных записей.
- Работа с API приложения.

## Технологический стек

**Backend:**
- Python 3.12
- Django 5.1.1
- Django REST Framework 3.15.2
- PostgreSQL
- Gunicorn 25.3.0

**Frontend:**
- React
- Node.js 18

**Инфраструктура и CI/CD:**
- Docker
- Docker Compose
- Nginx
- GitHub Actions
- Docker Hub

## Запуск проекта локально

### 1. Клонирование репозитория

```bash
git clone git@github.com:Nergal-19/kittygram_final.git
cd kittygram_final
```

### 2. Создание виртуального окружения

```bash
python -m venv venv
```

Активация в Windows:

```bash
venv\Scripts\activate
```

Активация в Linux/macOS:

```bash
source venv/bin/activate
```

### 3. Установка зависимостей backend

```bash
pip install -r backend/requirements.txt
```

### 4. Запуск backend

```bash
cd backend
python manage.py migrate
python manage.py runserver
```

## Развёртывание на сервере

Проект развёртывается в Docker-контейнерах с помощью Docker Compose.

Для production используются переменные окружения, заданные в `.env` на сервере:

```env
SECRET_KEY=your_secret_key
DEBUG=False
ALLOWED_HOSTS=your_domain,localhost,127.0.0.1
USE_SQLITE=False

POSTGRES_DB=your_database
POSTGRES_USER=your_user
POSTGRES_PASSWORD=your_password
DB_HOST=db
DB_PORT=5432
```

После настройки `.env` и размещения `docker-compose.production.yml` на сервере контейнеры можно запустить командой:

```bash
sudo docker compose -f docker-compose.production.yml up 
```

Миграции и сборка статических файлов выполняются командами:

```bash
sudo docker compose -f docker-compose.production.yml exec backend python manage.py migrate
sudo docker compose -f docker-compose.production.yml exec backend python manage.py collectstatic --noinput
```

## CI/CD

Автоматизация настроена с помощью GitHub Actions.

При push в любую ветку запускаются проверки backend и frontend. При push в ветку `main` дополнительно выполняются:

- Сборка Docker-образов backend, frontend и gateway.
- Публикация образов в Docker Hub.
- Подключение к серверу по SSH.
- Обновление контейнеров и выполнение миграций.
- Сбор статических файлов.

Для работы workflow в GitHub Secrets необходимо добавить:

- `DOCKER_PASSWORD` — пароль или токен Docker Hub.
- `HOST` — IP-адрес сервера.
- `USER` — имя пользователя сервера.
- `SSH_KEY` — приватный SSH-ключ.
- `SSH_PASSPHRASE` — парольная фраза ключа, если используется.
- `TELEGRAM_TOKEN` Токен Telegram-бота от BotFather.
- `TELEGRAM_TO` ID пользователя.

## Настройка Telegram-уведомлений

После успешного развёртывания Kittygram GitHub Actions может отправлять уведомление в Telegram.

### 1. Создание Telegram-бота

1. Откройте Telegram и найдите [@BotFather](https://t.me/BotFather).
2. Отправьте команду `/newbot`.
3. Укажите имя и username для бота.
4. Сохраните полученный токен. Он понадобится для настройки GitHub Secrets.

### 2. Настройка GitHub Secrets

Откройте репозиторий на GitHub:

**Settings → Secrets and variables → Actions → New repository secret**

Добавьте два секрета:

- `TELEGRAM_TOKEN` Токен Telegram-бота от BotFather.
- `TELEGRAM_TO` ID пользователя.

## Автор

Автор проекта: **Nergal-19**  
GitHub: https://github.com/Nergal-19
