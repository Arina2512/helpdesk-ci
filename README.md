# Helpdesk CI

Учебный сервис регистрации заявок в техническую поддержку. Дисциплина 3253.ДЕВ.F.26О DevOps, КТ 3.

## Инструменты

Node.js 22 (не ниже 22.13), npm, Git, Docker Desktop с интеграцией Ubuntu/WSL либо Docker Desktop для macOS. Команды выполняются в Bash.

## Проверки

```
npm ci
npm run lint
npm test
docker compose -f compose.test.yaml up -d --wait
DB_NAME=helpdesk_test DB_PORT=55432 npm run test:integration
docker compose -f compose.test.yaml down
```

Интеграционные тесты обращаются к настоящей отдельной БД helpdesk_test. Рабочая база helpdesk не затрагивается.

## Локальный запуск

```
docker compose up -d --build --wait
curl -f http://localhost:3000/health
curl -f -H 'Content-Type: application/json' -d '{"title":"VPN does not connect","priority":"high"}' http://localhost:3000/tickets
curl -f http://localhost:3000/tickets
docker compose down
```

Том helpdesk_data сохраняется. Не используйте down -v. Учебный пароль local_training_only предназначен только для локального стенда и одноразовой БД CI.

## Контрольная точка

Выберите стартовый проект и выполните Word-инструкцию: создайте Dockerfile, .dockerignore, .github/workflows/ci-cd.yml; добавьте приоритет critical со сроком реакции 15 минут и тесты; пройдите путь feature -> develop -> release -> main через реальные Pull Request.

В готовом варианте job lint запускает ESLint, test — Jest и настоящие API/SQL-проверки с PostgreSQL. build-and-push публикует образ только после успешных проверок при push в main. При PR и push в develop эта задача пропускается. GITHUB_TOKEN выдаёт GitHub автоматически; создавать PAT для workflow не нужно.

Заполните перед сдачей: ФИО, группа, ссылки на PR, упавший и успешный запуски Actions, полный SHA релизного коммита, адрес образа GHCR. Добавьте в README объяснение CI/Delivery/Deployment и порядок проверки опубликованного образа.

ФИО: Гюльметова Арина Р.

Группа: 3Р1

Ссылка на упавший запуск: https://github.com/Arina2512/helpdesk-ci/actions/runs/49143878882/job/151174952905?pr=2

Ссылка на успешный запуск: https://github.com/Arina2512/helpdesk-ci/actions/runs/49145758740

Полный SHA релизного коммита: 729505cfe6af7039876aef5434a43196f9c17b27

Адрес образа GHCR: ghcr.io/arina2512/helpdesk-ci:latest

Объяснение CI/Delivery/Deployment: 

CI: При каждом пуше в ветке 'main', 'develop' или создании Pull Request запускаются автоматические проверки (ESLint и тесты). Это позволяет обнаружить ошибки до того, как код попадет в основную ветку. 

Delivery: После успешного прохождения тестов в ветке `main` наш пайплайн автоматически собирает Docker-образ и публикует его в GitHub Container Registry (GHCR) с тегами 'latest' и полным SHA коммита. Это гарантирует, что в реестр попадает только проверенный артефакт.

Deployment: Процесс запуска опубликованного образа на сервере. В рамках этой работы автоматический деплой не настроен, запуск выполняется вручную с помощью Docker Compose.

Порядок проверки опубликованного образа:

1. Скачать образ из GHCR: docker pull ghcr.io/arina2512/helpdesk-ci:latest

2. Запустить приложение и базу данных: docker compose up -d --no-build

3. Проверить здоровье сервиса: curl -f http://localhost:3001/health

4. Создать заявку с приоритетом critical и проверить, что response_minutes равно 15: curl -f -H "Content-Type: application/json" -d '{"title":"Тестовая критическая заявка","priority":"critical"}' http://localhost:3001/tickets

5. Остановить контейнеры: docker compose down
