# Работа K2

Группа: ИТ-9.24.2-БЭ

Код студента (без ФИО): Rabaka

Что сделано: Изучен базовый образ devops-course:base и стенд из двух контейнеров (api и web); собрана собственная сборка devops-student:v1 с меткой студента; подготовлен compose.student.yaml с заменой образов и проверена сохранность данных после принудительного пересоздания API; запущен локальный registry, образ протегирован, отправлен (push) и скачан (pull); намеренно изменён порт API_URL на неверный, воспроизведена ошибка 503, причина найдена в логах и конфигурация исправлена на рабочий порт.

Команды и существенный вывод:

docker compose ps — два контейнера: devops-course-api-1 (healthy) и devops-course-web-1 (127.0.0.1:8080->8000/tcp, health: starting).

docker build -f lab/Dockerfile -t devops-student:v1 lab

docker image inspect devops-student:v1 --format '{{json .Config.Labels}}' → {"course.student":"IT-9.24.2-БЭ Rabaka"}

docker compose -f compose.student.yaml config, затем docker compose -f compose.student.yaml up -d; создана заявка №1.

docker compose -f compose.student.yaml up -d --no-deps --force-recreate api — после пересоздания оба контейнера на devops-student:v1 в статусе healthy, данные сохранились.

docker compose --profile registry up -d registry; docker tag devops-student:v1 localhost:5000/workshop:v1; docker push localhost:5000/workshop:v1 → digest sha256:0b398ed2…a4078d, size 856.

Изменён API_URL на http://api:9999, выполнен docker compose -f compose.student.yaml up -d web; docker compose -f compose.student.yaml logs web → upstream_unavailable, target: http://api:9999, <urlopen error [Errno 111] Connection refused>, ответ 503 на GET /api/requests.

Ожидал: Стенд из api и web поднимается на базовом образе; собственная сборка содержит метку студента и проходит health-check; при пересоздании контейнера API данные заявок сохраняются; образ успешно проходит цикл push/pull через локальный registry; при неверном порту API web возвращает 503, а в логах видна причина.

Получил: Все пункты подтверждены: оба контейнера запущены, метка course.student присутствует, после --force-recreate api стенд healthy и заявка №1 на месте, push вернул digest, ошибка 503 воспроизведена и диагностирована по логам (Connection refused к api:9999), после исправления порта конфигурация снова рабочая.

Почему это подтверждает результат: docker compose ps показывает фактическое состояние сервисов и health-check; inspect подтверждает, что собранный образ содержит требуемую метку; успешный up -d --force-recreate с сохранением заявки демонстрирует отделение данных от жизненного цикла контейнера; digest после push подтверждает, что образ принят registry; пара «503 + запись upstream_unavailable с целевым адресом» однозначно связывает симптом с неверным API_URL, а возврат к рабочему порту — с исправлением.

Ошибка и её исправление (если были): Намеренно задан неверный порт в API_URL (http://api:9999) — web отвечал 503, в логах Connection refused. Причина найдена по логам, порт возвращён на рабочий, конфигурация перезапущена.

Ответ на вопрос из задания: Данные сохраняются, потому что они вынесены в том (volume), а не в слой контейнера — --force-recreate пересоздаёт контейнер, но не том. Ошибка 503 при недоступном upstream — ожидаемое поведение web-прокси: он не может установить соединение с API и возвращает 503, фиксируя событие upstream_unavailable с целевым адресом, что и позволяет быстро локализовать проблему конфигурации.

Ссылки на Actions/образ (если нужны): Локальный registry localhost:5000/workshop:v1, digest sha256:0b398ed22e6994e1770baea3537cb45dca980a3aea3480c890ac19506ae4078d.

Использованные источники и помощь, в том числе ИИ: Материалы курса и шаблон отчёта; вывод команд docker compose, docker build, docker image inspect, docker push, docker compose logs. ИИ использован для оформления отчёта по шаблону.