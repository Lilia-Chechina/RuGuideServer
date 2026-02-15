# API и Swagger (OpenAPI)

## Документация API

Спецификация OpenAPI 3.0: **`/openapi.yaml`** (отдаётся статикой при запуске сервера).

После запуска:
- Открой в браузере: `http://127.0.0.1:8080/openapi.yaml` — сырой YAML.
- Чтобы смотреть в Swagger UI: зайди на https://editor.swagger.io и вставь URL `http://127.0.0.1:8080/openapi.yaml` (File → Import URL) или скопируй содержимое `Public/openapi.yaml`.

## Основные эндпоинты

| Метод | Путь | Описание |
|-------|------|----------|
| GET  | /api/cities | Список городов |
| GET  | /api/cities/:id | Город по ID |
| POST | /api/cities | Создать город |
| PUT  | /api/cities/:id | Обновить город |
| DELETE | /api/cities/:id | Удалить город |
| GET  | /api/routes | Список маршрутов (?cityId=...) |
| GET  | /api/routes/:id | Маршрут по ID |
| POST | /api/routes | Создать маршрут |
| PUT  | /api/routes/:id | Обновить маршрут |
| DELETE | /api/routes/:id | Удалить маршрут |
| POST | /api/batch-import | Батчевая загрузка (entity: cities | interests, records: [...]) |
| GET  | /api/reports/route-ratings | Отчёт по VIEW (рейтинги маршрутов) |

Транзакции: создание маршрута с местами (route + route_places) можно реализовать в одном запросе/транзакции при расширении API.
