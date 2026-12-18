# Kittygram — CI/CD

Kittygram (Django + React) в Docker-контейнерах:

| Контейнер | Образ | Назначение |
|---|---|---|
| `gateway` | `<логин>/kittygram_gateway` | Nginx: раздаёт статику и медиа, проксирует `/api/` и `/admin/` |
| `backend` | `<логин>/kittygram_backend` | Django + gunicorn |
| `frontend` | `<логин>/kittygram_frontend` | сборка React, копируется в volume `static` |
| `postgres` | `postgres:13` | база данных |

Volumes: `static` (статика backend и frontend), `media` (загрузки пользователей), `pg_data` (данные PostgreSQL).

При пуше в `main` GitHub Actions выполняет: тесты → сборка и push образов на Docker Hub → деплой на сервер → автотесты на развёрнутом проекте → уведомление в Telegram.

---

## Локальный запуск (по желанию)

```bash
cp .env.example .env          # при необходимости поправьте значения
docker compose up -d --build
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic --no-input
docker compose exec backend sh -c "mkdir -p /backend_static/static && cp -r /app/collected_static/. /backend_static/static/"
docker compose exec backend python manage.py createsuperuser   # по желанию
```

Приложение: http://localhost:9000, админка: http://localhost:9000/admin/

---

# Установка и деплой на сервер Ubuntu: пошаговая инструкция

Порядок: подготовка → сервер → Docker → SSH-ключ → Docker Hub → Telegram → репозиторий → секреты → деплой → проверка.

## Шаг 0. Что понадобится

- Аккаунт GitHub.
- Аккаунт Docker Hub.
- Аккаунт Telegram.
- Виртуальная машина Ubuntu из «Учебных окружений» (https://infra.education-services.ru/activate/cse-linux). Если она остановлена, запустите её заново. Запишите:
  - **IP-адрес** ВМ;
  - **имя пользователя** для входа по SSH;
  - **свой id** в сервисе (вида `s123456`).
- На вашем компьютере: установленный `git` и этот проект.

## Шаг 1. Подключение к серверу

На вашем компьютере:

```bash
ssh ПОЛЬЗОВАТЕЛЬ@IP_СЕРВЕРА
```

Шаги 2 и 3 выполняются **на сервере**.

## Шаг 2. Установка Docker на сервере

1. Обновите список пакетов и установите утилиты:
   ```bash
   sudo apt update
   sudo apt install -y ca-certificates curl
   ```
2. Добавьте GPG-ключ репозитория Docker:
   ```bash
   sudo install -m 0755 -d /etc/apt/keyrings
   sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
   sudo chmod a+r /etc/apt/keyrings/docker.asc
   ```
3. Подключите репозиторий:
   ```bash
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   ```
4. Установите Docker и плагин Compose:
   ```bash
   sudo apt update
   sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   sudo systemctl enable --now docker
   ```
5. Проверьте установку:
   ```bash
   sudo docker --version
   sudo docker compose version
   sudo docker run --rm hello-world
   ```
6. Проверьте, что `sudo` работает без пароля (workflow выполняет `sudo docker ...`):
   ```bash
   sudo -n true && echo OK
   ```
   Если вместо `OK` просит пароль, добавьте пользователя в группу docker:
   ```bash
   sudo usermod -aG docker $USER
   ```
   Перезайдите по SSH и уберите слово `sudo` перед `docker` в шаге деплоя файла `.github/workflows/main.yml` (и в копии `kittygram_workflow.yml`).

## Шаг 3. Папка проекта и порт

1. Создайте директорию:
   ```bash
   mkdir -p ~/kittygram
   ```
2. Убедитесь, что порт 9000 свободен:
   ```bash
   sudo ss -tulpn | grep ':9000' || echo "порт 9000 свободен"
   ```
   Если порт занят, выберите другой (например, 9001). Замените `9000:80` на `9001:80` в `docker-compose.yml` и `docker-compose.production.yml` и укажите тот же порт в `tests.yml`.
3. Если на сервере включён файрвол `ufw`, откройте порт:
   ```bash
   sudo ufw status
   sudo ufw allow 9000/tcp
   ```
   Также проверьте, что порт не закрыт в настройках «Учебных окружений».

Выйдите с сервера командой `exit`.

## Шаг 4. SSH-ключ для деплоя

Выполняется **на вашем компьютере**.

1. Создайте ключ. Passphrase оставьте пустым (нажмите Enter дважды):
   ```bash
   ssh-keygen -t ed25519 -f kittygram_deploy -C "github-actions"
   ```
   Появятся два файла: `kittygram_deploy` (приватный) и `kittygram_deploy.pub` (публичный).
2. Скопируйте публичный ключ на сервер:
   ```bash
   ssh-copy-id -i kittygram_deploy.pub ПОЛЬЗОВАТЕЛЬ@IP_СЕРВЕРА
   ```
3. Проверьте вход по ключу:
   ```bash
   ssh -i kittygram_deploy ПОЛЬЗОВАТЕЛЬ@IP_СЕРВЕРА
   ```
4. Выведите приватный ключ и скопируйте его **целиком**, включая строки `-----BEGIN ...-----` и `-----END ...-----`:
   ```bash
   cat kittygram_deploy
   ```
   Это значение секрета `SSH_KEY` (шаг 8).

Приватный ключ нельзя добавлять в репозиторий и показывать другим.

## Шаг 5. Docker Hub

1. Войдите на https://hub.docker.com и запомните свой **логин**.
2. Создайте токен доступа: Account settings → Personal access tokens → Generate new token. Права: **Read & Write**. Скопируйте токен сразу, потом он не показывается. Он используется вместо пароля (секрет `DOCKER_PASSWORD`).
3. Репозитории `kittygram_backend`, `kittygram_frontend`, `kittygram_gateway` создадутся автоматически при первом push. После этого сделайте их **публичными**: репозиторий → Settings → Visibility → Public. Иначе тест `test_dockerhub_images` не пройдёт.

## Шаг 6. Telegram-бот

1. В Telegram откройте `@BotFather`, отправьте `/newbot`, задайте имя и username. Сохраните выданный **токен** (секрет `TELEGRAM_TOKEN`).
2. Откройте своего бота и нажмите **Start**. Без этого бот не сможет вам писать.
3. Узнайте свой числовой id у бота `@userinfobot` (секрет `TELEGRAM_TO`).

## Шаг 7. Репозиторий GitHub и файл tests.yml

1. Создайте на GitHub **новый публичный пустой** репозиторий (без README и .gitignore).
2. Заполните `tests.yml` в корне проекта, заменив **все** заглушки:
   ```yaml
   repo_owner: ваш_логин_github
   kittygram_domain: http://IP_СЕРВЕРА:9000
   dockerhub_username: ваш_логин_dockerhub
   EDU_PROVISIONING_ID: s123456
   ```
   `s123456` замените своим id из «Учебных окружений», пример `s000000` тест отклонит. Адрес должен быть вида `http://46.21.246.27:9000`: без угловых скобок и русских букв.
3. Убедитесь, что в проекте нет файла `.env` (он указан в `.gitignore` и в репозиторий попадать не должен).

## Шаг 8. Секреты GitHub

В репозитории: Settings → Secrets and variables → Actions → New repository secret. Создайте секреты:

| Имя | Значение |
|---|---|
| `DOCKER_USERNAME` | логин Docker Hub |
| `DOCKER_PASSWORD` | токен Docker Hub (шаг 5) |
| `HOST` | IP сервера |
| `USER` | имя пользователя на сервере |
| `SSH_KEY` | приватный SSH-ключ целиком (шаг 4) |
| `SSH_PASSPHRASE` | **необязательно**: нужен, только если у ключа есть passphrase. Для ключа без пароля секрет не создавайте |
| `ENV_FILE` | содержимое `.env` (см. ниже) |
| `TELEGRAM_TO` | ваш Telegram id |
| `TELEGRAM_TOKEN` | токен бота |

Пример значения `ENV_FILE`:

```
POSTGRES_DB=kittygram
POSTGRES_USER=kittygram_user
POSTGRES_PASSWORD=придумайте_надёжный_пароль
SECRET_KEY=длинная_случайная_строка
DEBUG=False
ALLOWED_HOSTS=*
DB_HOST=postgres
DB_PORT=5432
```

Случайную строку для `SECRET_KEY` можно получить командой `openssl rand -base64 48`. Строку `DOCKERHUB_USERNAME` добавлять не нужно: workflow допишет её в `.env` сам.

## Шаг 9. Первый деплой

В папке проекта на вашем компьютере:

```bash
git init
git branch -M main
git add .
git commit -m "Kittygram CI/CD"
git remote add origin https://github.com/ЛОГИН/РЕПОЗИТОРИЙ.git
git push -u origin main
```

Откройте вкладку **Actions** репозитория. Задачи выполняются по порядку:

1. `tests`: flake8 (PEP8), `manage.py check`, тесты репозитория, тесты фронтенда.
2. `build_and_push_to_docker_hub`: сборка и отправка трёх образов.
3. `deploy`:
   - копирует `docker-compose.production.yml` в `~/kittygram`;
   - создаёт `.env` из секрета `ENV_FILE`;
   - выполняет `pull`, `down`, `up -d`;
   - применяет миграции, собирает статику и копирует её в volume `static`.
4. `post_deploy_tests`: полный `pytest` против развёрнутого сайта.
5. `send_message`: сообщение об успехе в Telegram.

Если задача красная, откройте её лог: ошибка видна в последнем выполненном шаге.

**Важно:** после первого push сделайте образы на Docker Hub публичными (шаг 5, п. 3). Если `post_deploy_tests` уже упал, нажмите **Re-run all jobs**.

## Шаг 10. Проверка результата

1. На сервере:
   ```bash
   cd ~/kittygram
   sudo docker compose -f docker-compose.production.yml ps
   ```
   `postgres`, `backend`, `gateway` должны быть `Up`. `frontend` после копирования статики завершается сам, это нормально.
2. Откройте `http://IP_СЕРВЕРА:9000`. Должна открыться страница Kittygram. Зарегистрируйтесь, войдите и добавьте кота с фото.
3. По желанию создайте администратора:
   ```bash
   sudo docker compose -f docker-compose.production.yml exec backend python manage.py createsuperuser
   ```
   Админка: `http://IP_СЕРВЕРА:9000/admin/`.
4. В Telegram должно прийти сообщение об успешном деплое.

Каждый следующий `git push` в `main` повторяет весь процесс автоматически.

## Если что-то не работает

| Симптом | Что делать |
|---|---|
| Сайт не открывается снаружи | На сервере `curl -I http://localhost:9000`. Если локально отвечает, откройте порт (шаг 3) |
| Страница есть, но стили и JS не грузятся | Скопируйте статику вручную: `sudo docker compose -f docker-compose.production.yml exec backend sh -c "mkdir -p /backend_static/static && cp -r /app/collected_static/. /backend_static/static/"` |
| `permission denied` при деплое | Проверьте sudo без пароля или группу docker (шаг 2, п. 6) |
| Ошибка входа в Docker Hub | Проверьте `DOCKER_USERNAME` и `DOCKER_PASSWORD`; токен должен иметь права Read & Write |
| Ошибка SSH в `deploy` | Проверьте `HOST`, `USER`, `SSH_KEY` (ключ целиком) |
| Ошибки бэкенда | `sudo docker compose -f docker-compose.production.yml logs --tail=100 backend` |
| 502 от Nginx | Бэкенд не запущен: смотрите его логи и `ps` |
| Тест Docker Hub падает с 400/404 | Проверьте `dockerhub_username` в `tests.yml` и публичность образов |
| Тест `test_edu_provisioning_id` падает | В `tests.yml` остался `s000000`, укажите свой id |

Полезные команды на сервере:

```bash
cd ~/kittygram
sudo docker compose -f docker-compose.production.yml ps
sudo docker compose -f docker-compose.production.yml logs -f backend
sudo docker compose -f docker-compose.production.yml restart gateway
```

---

## Что изменено в проекте относительно исходного репозитория

- `settings.py`: PostgreSQL и настройки из переменных окружения (без `POSTGRES_DB` используется SQLite для локальных тестов и CI), `DEBUG` по умолчанию выключен.
- `backend/Dockerfile` (gunicorn); в `requirements.txt` добавлены `gunicorn` и `requests`, удалён `pytest-pythonpath` (несовместим с pytest 8, в `pytest.ini` используется встроенный `pythonpath`).
- `nginx/nginx.conf`: проксирование `/api/` и `/admin/`, раздача `/media/` и статики.
- Код бэкенда приведён к PEP8 (проверяется flake8 в CI).
- `.env` в репозиторий не попадает (`.gitignore`), хранится в секрете `ENV_FILE`.
