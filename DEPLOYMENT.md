# Запуск Kittygram

## Локальная среда

1. Скопируйте `.env.example` в `.env`.
2. Замените пароль PostgreSQL и секретный ключ Django случайными значениями.
3. Выполните `docker compose up --build -d`.
4. Откройте http://localhost:9000/.

Backend применяет миграции и собирает статику при запуске. Frontend копирует
сборку в общий том. Nginx обслуживает статику, медиа, API и админку.

## GitHub Actions

Workflow `.github/workflows/main.yml` проверяет backend и frontend, собирает
три образа и при наличии настроек публикует их на Docker Hub. Для публикации
добавьте в GitHub Actions secrets `DOCKERHUB_USERNAME` и `DOCKERHUB_TOKEN`.
Без них образы собираются только для проверки.

Для автоматического развёртывания задайте `SERVER_HOST`, `SERVER_USER`,
`SERVER_SSH_KEY`, `SERVER_KNOWN_HOSTS` и `SERVER_DEPLOY_PATH`. На сервере
должны быть Docker Compose и каталог развёртывания с подготовленным `.env`.
В `.env` укажите имя Docker Hub, реальные домены в `DJANGO_ALLOWED_HOSTS`,
надежные пароли и `DJANGO_BEHIND_PROXY=True` при работе за внешним HTTPS-прокси.
Публичный ключ сервера в `SERVER_KNOWN_HOSTS` необходимо проверить заранее.
Внешний Nginx должен направлять домен Kittygram на `127.0.0.1:9000`.

Для уведомлений после развёртывания добавьте `TELEGRAM_BOT_TOKEN` и
`TELEGRAM_CHAT_ID`. Секреты хранятся в настройках GitHub Actions и на сервере.

## Проверка задания

После развёртывания обоих проектов скопируйте `tests.yml.example` в
`tests.yml` и укажите фактические HTTPS-адреса и имя Docker Hub. Для запуска
проверок установите `backend/requirements.txt` в виртуальное окружение и
выполните `pytest` из корня репозитория.
