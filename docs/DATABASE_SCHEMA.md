# Схема БД RuGuide

## 1. `users`

Пользователи и энтузиасты (один аккаунт)

| Колонка        | Тип         | Ограничения        | Описание                    |
|----------------|-------------|--------------------|-----------------------------|
| id             | UUID        | PK, DEFAULT gen_random_uuid() | |
| phone          | VARCHAR(20) | UNIQUE, NOT NULL   | Номер телефона (логин)      |
| role           | VARCHAR(20) | NOT NULL, CHECK    | `'user'` \| `'enthusiast'`  |
| display_name   | VARCHAR(100)|                    | Имя для отображения         |
| native_city_id | UUID        | FK → cities(id) ON DELETE SET NULL | Родной город |
| avatar_url     | VARCHAR(500)|                    | Ссылка на аватар            |
| created_at     | TIMESTAMPTZ | NOT NULL, DEFAULT now() | |
| updated_at     | TIMESTAMPTZ | NOT NULL, DEFAULT now() | |

**CHECK:** `role IN ('user', 'enthusiast')`

**Связи:** 1:N с `reviews`, `routes` (author), `trips`; N:M с `interests` через `user_interests`.

---

## 2. `cities`

Города для маршрутов и поездок.

| Колонка    | Тип          | Ограничения        | Описание        |
|------------|--------------|--------------------|-----------------|
| id         | UUID         | PK, DEFAULT gen_random_uuid() | |
| name       | VARCHAR(100) | NOT NULL           | Название города |
| country    | VARCHAR(100) | NOT NULL           | Страна          |
| timezone   | VARCHAR(50)  |                    | Часовой пояс    |
| created_at | TIMESTAMPTZ  | NOT NULL, DEFAULT now() | |

**Связи:** 1:N с `places`, `routes`, `trips`, `users` (native_city_id).

---

## 3. `places`

Подкарточки: место, музей, экскурсия, природа, активность, еда.

| Колонка        | Тип           | Ограничения        | Описание                          |
|----------------|---------------|--------------------|-----------------------------------|
| id             | UUID          | PK                 |                                   |
| city_id        | UUID          | FK → cities, NOT NULL | Город                          |
| type           | VARCHAR(20)   | NOT NULL, CHECK    | Тип подкарточки                   |
| name           | VARCHAR(200)  | NOT NULL           | Название                          |
| description    | TEXT          |                    | Описание                          |
| age_rating     | VARCHAR(10)   | CHECK              | `'0+'` \| `'12+'` \| `'18+'`      |
| duration_minutes| INT          | CHECK (>= 0)       | Длительность в минутах            |
| load_level     | INT           | CHECK (1–5)        | Нагрузка 1–5                      |
| price_min      | NUMERIC(10,2) | CHECK (>= 0)       | Мин. цена                         |
| price_max      | NUMERIC(10,2) | CHECK (>= 0)       | Макс. цена                        |
| seasonality    | VARCHAR(20)   |                    | Сезон (лето, зима, круглый год)   |
| author_id      | UUID          | FK → users ON DELETE SET NULL | Энтузиаст-автор (nullable) |
| created_at     | TIMESTAMPTZ   | NOT NULL           |                                   |
| updated_at     | TIMESTAMPTZ   | NOT NULL           |                                   |

**CHECK:**  
`type IN ('place', 'museum', 'tour', 'nature', 'activity', 'food')`  
`price_max >= price_min` (при обоих не null)

**Связи:** N:M с `routes` через `route_places`; 1:N от `users` (author_id).

---

## 4. `routes`

Маршрут = цепочка мест. author_id = NULL → базовый маршрут.

| Колонка       | Тип           | Ограничения        | Описание              |
|---------------|---------------|--------------------|-----------------------|
| id            | UUID          | PK                 |                       |
| city_id       | UUID          | FK → cities, NOT NULL | Город              |
| author_id     | UUID          | FK → users ON DELETE SET NULL | Энтузиаст (null = базовый) |
| title         | VARCHAR(200)  | NOT NULL           | Название маршрута      |
| description   | TEXT          |                    | Описание              |
| duration_days | INT           | NOT NULL, CHECK (>= 1) | Длительность в днях |
| price_level   | INT           | CHECK (1–5)        | Уровень цен 1–5       |
| load_level    | INT           | CHECK (1–5)        | Нагрузка 1–5          |
| seasonality   | VARCHAR(50)   |                    | Сезонность            |
| created_at    | TIMESTAMPTZ   | NOT NULL           |                       |
| updated_at    | TIMESTAMPTZ   | NOT NULL           |                       |

**Связи:** 1:N с `route_places`, `reviews`; N:M с `places` через `route_places`; N:M с `trips` через `trip_routes`.

---

## 5. `route_places`

Состав маршрута: порядок мест (N:M routes ↔ places).

| Колонка    | Тип  | Ограничения        | Описание          |
|------------|------|--------------------|-------------------|
| id         | UUID | PK                 |                   |
| route_id   | UUID | FK → routes ON DELETE CASCADE, NOT NULL | |
| place_id   | UUID | FK → places ON DELETE CASCADE, NOT NULL | |
| sort_order | INT  | NOT NULL, CHECK (>= 0) | Порядок в маршруте |

**UNIQUE:** `(route_id, place_id)` — одно место один раз в маршруте.  
**UNIQUE:** `(route_id, sort_order)` — уникальный порядок (опционально, если нужна строгая последовательность).

**Связи:** N:M между `routes` и `places`.

---

## 6. `interests`

Справочник интересов (еда, история, природа, активный отдых и т.д.).

| Колонка    | Тип          | Ограничения        | Описание   |
|------------|--------------|--------------------|------------|
| id         | UUID         | PK                 |            |
| name       | VARCHAR(100) | UNIQUE, NOT NULL   | Название   |
| slug       | VARCHAR(100) | UNIQUE             | Для API/URL |
| created_at | TIMESTAMPTZ  | NOT NULL           |            |

**Связи:** N:M с `users` через `user_interests`.

---

## 7. `user_interests`

Интересы пользователя (онбординг, рекомендации).

| Колонка     | Тип  | Ограничения | Описание |
|-------------|------|-------------|----------|
| user_id     | UUID | FK → users ON DELETE CASCADE, NOT NULL | |
| interest_id | UUID | FK → interests ON DELETE CASCADE, NOT NULL | |

**PRIMARY KEY:** `(user_id, interest_id)`.

**Связи:** N:M между `users` и `interests`.

---

## 8. `reviews`

Отзывы к маршрутам, местам или авторам (один тип цели на запись).

| Колонка          | Тип         | Ограничения        | Описание                    |
|------------------|-------------|--------------------|-----------------------------|
| id               | UUID        | PK                 |                             |
| user_id          | UUID        | FK → users ON DELETE CASCADE, NOT NULL | Кто написал |
| target_type      | VARCHAR(20) | NOT NULL, CHECK   | `'route'` \| `'place'` \| `'user'` |
| target_route_id  | UUID        | FK → routes ON DELETE CASCADE | Заполнен если target_type = 'route' |
| target_place_id  | UUID        | FK → places ON DELETE CASCADE | Заполнен если target_type = 'place' |
| target_user_id   | UUID        | FK → users ON DELETE CASCADE | Заполнен если target_type = 'user' |
| rating           | INT         | NOT NULL, CHECK (1–5) | Оценка 1–5              |
| body             | TEXT        |                    | Текст отзыва                |
| created_at       | TIMESTAMPTZ | NOT NULL           |                             |
| updated_at       | TIMESTAMPTZ | NOT NULL           |                             |

**CHECK:** ровно один из `target_route_id`, `target_place_id`, `target_user_id` не NULL в зависимости от `target_type` (можно реализовать триггером или тремя CHECK).

**Связи:** 1:N от `users`; полиморфная связь к route / place / user.

---

## 9. `trips`

Поездка пользователя (город, даты, с детьми, бюджет).

| Колонка     | Тип           | Ограничения        | Описание        |
|-------------|---------------|--------------------|-----------------|
| id          | UUID          | PK                 |                 |
| user_id     | UUID          | FK → users ON DELETE CASCADE, NOT NULL | |
| city_id     | UUID          | FK → cities, NOT NULL | Город поездки |
| start_date  | DATE          | NOT NULL           | Начало          |
| end_date    | DATE          | NOT NULL           | Конец           |
| with_kids   | BOOLEAN       | DEFAULT false      | С детьми        |
| budget_min  | NUMERIC(12,2) | CHECK (>= 0)       | Мин. бюджет     |
| budget_max  | NUMERIC(12,2) | CHECK (>= 0)       | Макс. бюджет    |
| created_at  | TIMESTAMPTZ   | NOT NULL           |                 |
| updated_at  | TIMESTAMPTZ   | NOT NULL           |                 |

**CHECK:** `end_date >= start_date`, `budget_max >= budget_min` (при обоих не null).

**Связи:** 1:N от `users`; N:M с `routes` через `trip_routes`.

---

## 10. `trip_routes`

Маршруты, добавленные в поездку (сохранённые / запланированные).

| Колонка    | Тип         | Ограничения        | Описание           |
|------------|-------------|--------------------|--------------------|
| id         | UUID        | PK                 |                    |
| trip_id    | UUID        | FK → trips ON DELETE CASCADE, NOT NULL | |
| route_id   | UUID        | FK → routes ON DELETE CASCADE, NOT NULL | |
| sort_order | INT         | NOT NULL, CHECK (>= 0) | Порядок в поездке |
| status     | VARCHAR(20) | DEFAULT 'planned', CHECK | planned / in_progress / completed |
| created_at | TIMESTAMPTZ | NOT NULL           |                    |

**UNIQUE:** `(trip_id, route_id)`.

**Связи:** N:M между `trips` и `routes`.

---

## 11. `audit_log`

Журнал аудита изменений (триггеры пишут сюда при INSERT/UPDATE/DELETE).

| Колонка    | Тип         | Ограничения  | Описание                |
|------------|-------------|--------------|-------------------------|
| id         | BIGSERIAL   | PK           |                         |
| table_name | VARCHAR(64) | NOT NULL     | Имя таблицы              |
| record_id  | VARCHAR(64) | NOT NULL     | ID записи (UUID строкой)|
| action     | VARCHAR(10) | NOT NULL, CHECK | 'INSERT' \| 'UPDATE' \| 'DELETE' |
| old_data   | JSONB       |              | Старое состояние         |
| new_data   | JSONB       |              | Новое состояние         |
| changed_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | |
| changed_by | VARCHAR(64) |              | user_id или 'system'    |

**Связи:** нет FK (служебная таблица).

---

## Сводка по связям

| Связь        | Тип | Таблицы                    |
|--------------|-----|----------------------------|
| users ↔ cities (native) | 1:N | users.native_city_id → cities |
| cities → places | 1:N | places.city_id → cities    |
| cities → routes | 1:N | routes.city_id → cities    |
| users → routes (author) | 1:N | routes.author_id → users  |
| routes ↔ places | N:M | route_places               |
| users ↔ interests | N:M | user_interests             |
| users → reviews | 1:N | reviews.user_id → users    |
| reviews → routes/places/users | 1:N | target_*_id               |
| users → trips | 1:N | trips.user_id → users      |
| cities → trips | 1:N | trips.city_id → cities     |
| trips ↔ routes | N:M | trip_routes                |

**Итого:** 11 таблиц, у каждой ≥ 5 атрибутов; есть 1:N и N:M; журнал аудита — отдельная таблица.

---

## Порядок создания (зависимости)

1. `cities`  
2. `users` (зависит от cities для native_city_id)  
3. `interests`  
4. `user_interests`  
5. `places`  
6. `routes`  
7. `route_places`  
8. `reviews`  
9. `trips`  
10. `trip_routes`  
11. `audit_log`  

Триггеры аудита вешаются на нужные таблицы после их создания.

---

## Запуск миграций

1. Запусти PostgreSQL (из корня проекта):
   ```bash
   docker compose up -d
   ```

2. Задай переменные окружения и выполни миграции (из папки `RuGuideBackend`):
   ```bash
   export DATABASE_HOST=localhost DATABASE_PORT=5432
   export DATABASE_USERNAME=ruguide_main_user DATABASE_PASSWORD=lilixmeow DATABASE_NAME=ruguide
   swift run RuGuideBackend migrate
   ```

   Либо используй `app.env` с переменными `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`, `DATABASE_NAME` и выполни:
   ```bash
   set -a && source ../app.env && set +a && swift run RuGuideBackend migrate
   ```
