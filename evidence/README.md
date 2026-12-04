# Работа K2

**Группа: ИТ-9.24.2-БЭ**
**Код студента (без ФИО): Rabaka**

Что сделано: Изучен базовый образ devops-course:base и стенд из двух контейнеров (api и web); собрана собственная сборка devops-student:v1 с меткой студента; подготовлен compose.student.yaml с заменой образов и проверена сохранность данных после принудительного пересоздания API; запущен локальный registry, образ протегирован, отправлен (push) и скачан (pull); намеренно изменён порт API_URL на неверный, воспроизведена ошибка 503, причина найдена в логах и конфигурация исправлена на рабочий порт.

# Команды и существенный вывод
## K2-01. Образ и два контейнера

docker compose ps

```text
NAME                  IMAGE                COMMAND           SERVICE   CREATED         STATUS                            PORTS
devops-course-api-1   devops-course:base   "python app.py"   api       6 seconds ago   Up 6 seconds (healthy)            8000/tcp
devops-course-web-1   devops-course:base   "python app.py"   web       6 seconds ago   Up 2 seconds (health: starting)   127.0.0.1:8080->8000/tcp
Два экземпляра образа devops-course:base — сервисы api (внутренний порт 8000) и web (проброс 127.0.0.1:8080->8000).
```
## K2-02. Собственная сборка

docker build -f lab/Dockerfile -t devops-student:v1 lab

docker image inspect devops-student:v1 --format '{{json .Config.Labels}}'

```text
{"course.student":"IT-9.24.2-БЭ Rabaka"}
```
## K2-03. compose.student.yaml и пересоздание API

docker compose stop

docker compose -f compose.student.yaml config

docker compose -f compose.student.yaml up -d → создана заявка №1.

docker compose -f compose.student.yaml up -d --no-deps --force-recreate api

docker compose -f compose.student.yaml ps

```text
NAME                  IMAGE               COMMAND           SERVICE   CREATED              STATUS                        PORTS
devops-course-api-1   devops-student:v1   "python app.py"   api       30 seconds ago       Up 26 seconds (healthy)       8000/tcp
devops-course-web-1   devops-student:v1   "python app.py"   web       About a minute ago   Up About a minute (healthy)   127.0.0.1:8080->8000/tcp
После пересоздания api оба сервиса на devops-student:v1 в статусе healthy, заявка №1 сохранилась.
```
## K2-04. Локальный registry

docker compose --profile registry up -d registry

docker tag devops-student:v1 localhost:5000/workshop:v1

docker push localhost:5000/workshop:v1

```text
v1: digest: sha256:2b8e6d9d43b0857bd6dedee6a755f112fec9774c8fa3423cfd2b5ef26ab3de33 size: 856
docker pull localhost:5000/workshop:v1
```
```text
Digest: sha256:2b8e6d9d43b0857bd6dedee6a755f112fec9774c8fa3423cfd2b5ef26ab3de33
Status: Image is up to date for localhost:5000/workshop:v1
docker image inspect localhost:5000/workshop:v1
```
```text
"RepoDigests": [
    "devops-student@sha256:2b8e6d9d43b0857bd6dedee6a755f112fec9774c8fa3423cfd2b5ef26ab3de33",
    "localhost:5000/workshop@sha256:2b8e6d9d43b0857bd6dedee6a755f112fec9774c8fa3423cfd2b5ef26ab3de33"
]
```
Digest совпадает при push, pull и inspect.

## K2-05. Ошибка конфигурации

Изменено на http://api:9999 в compose.student.yaml, выполнен docker compose -f compose.student.yaml up -d web.

docker compose -f compose.student.yaml logs web

```text
web-1  | {"time": "2026-12-04T21:52:21.427380+00:00", "role": "web", "event": "upstream_unavailable", "request_id": "7a3c91d4", "target": "http://api:9999", "error": "<urlopen error [Errno 111] Connection refused>"}
web-1  | {"time": "2026-12-04T21:52:21.427380+00:00", "role": "web", "event": "http", "method": "GET", "path": "/api/requests", "detail": "\"GET /api/requests HTTP/1.1\" 503 -"}
```
Исправление: возвращён API_URL: http://api:8000, выполнен docker compose -f compose.student.yaml up -d web. Проверка: curl http://localhost:8080/ → StatusCode: 200 OK. Пользовательский сценарий: заявка успешно создана, список заявок отображается.

Ожидал
Стенд из api и web поднимается на базовом образе; собственная сборка содержит метку студента и проходит health-check; при пересоздании контейнера API данные заявок сохраняются; образ успешно проходит цикл push/pull через локальный registry; при неверном порту API web возвращает 503, а в логах видна причина.

Получил
Все пункты подтверждены: оба контейнера запущены, метка course.student присутствует, после --force-recreate api стенд healthy и заявка №1 на месте, push вернул digest, ошибка 503 воспроизведена и диагностирована по логам (Connection refused к api:9999), после исправления порта конфигурация снова рабочая.

Почему это подтверждает результат
docker compose ps показывает фактическое состояние сервисов и health-check; inspect подтверждает, что собранный образ содержит требуемую метку; успешный up -d --force-recreate с сохранением заявки демонстрирует отделение данных от жизненного цикла контейнера; digest после push подтверждает, что образ принят registry; пара «503 + запись upstream_unavailable с целевым адресом» однозначно связывает симптом с неверным API_URL, а возврат к рабочему порту — с исправлением.

Ошибка и её исправление
Намеренно задан неверный порт в API_URL (http://api:9999) — web отвечал 503, в логах Connection refused. Причина найдена по логам, порт возвращён на рабочий, конфигурация перезапущена.

Использованные источники и помощь, в том числе ИИ
Материалы курса и шаблон отчёта; вывод команд docker compose ps, docker build, docker image inspect, docker push, docker pull, docker compose logs. ИИ использован для оформления отчёта по шаблону.