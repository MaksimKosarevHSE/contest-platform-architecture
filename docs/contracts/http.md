# Внешний HTTP API

NGINX принимает HTTPS. `app.contest.example` обслуживает `/api`, `auth.contest.example` — `/auth`. Вызовы Auth из браузера разрешены с `https://app.contest.example`. Для закрытых операций передаём `Authorization: Bearer <access_token>`. NGINX возвращает `X-Request-ID`.

## Учётная запись и вход

| Метод | Запрос | Ответ |
|---|---|---|
| `POST /auth/register` | `login`, `password` | `201` с `user_id`, `409` для занятого логина. |
| `POST /auth/login` | `login`, `password` | `200` с `access_token` и `expires_in` в секундах, `401` при неверных данных. |
| `POST /auth/logout` | Bearer текущего токена | `204` после отзыва. Повтор с тем же отозванным токеном до истечения срока возвращает `204`. |

Пароли хешируются с Argon2id и солью. Автор меняет свои задачи, организатор — свои контесты.

## Задачи и контесты

| Метод | Запрос и результат |
|---|---|
| `GET /api/problems` | Публичный список. В элементах `problem_id`, `title`, `current_version_id`. |
| `GET /api/problems/{id}` | Условие, примеры и ограничения текущей версии. |
| `POST /api/problems` | `title` → `201` с `problem_id`. |
| `POST /api/problems/{id}/versions` | Multipart с `package` и `metadata` (`title`, `statement_markdown`, `examples`, `limits`, `languages`, `visibility`) → `201` с `problem_version_id`. |
| `POST /api/problems/{id}/versions/{version_id}/publish` | Публикует версию. `200` с ID и статусом, повтор безопасен. |
| `GET /api/contests` | Доступные опубликованные контесты с ID, названием и временем. |
| `GET /api/contests/{id}` | Расписание и состояние контеста. |
| `POST /api/contests` | `title`, `start_at`, `end_at`, `visibility` → `201` с `contest_id`. |
| `PUT /api/contests/{id}/problems/{slot}` | `problem_version_id` → `200` с `contest_problem_id`. Повтор сохраняет слот и ID. |
| `PUT /api/contests/{id}/access/{user_id}` | Даёт участнику доступ к закрытому контесту. |
| `POST /api/contests/{id}/publish` | Публикует расписание и закрепляет состав. `409` для неполного черновика. |
| `POST /api/contests/{id}/registrations` | `201` при новой регистрации, `200` при повторе, `409` после закрытия регистрации. |
| `GET /api/contests/{id}/problems/{slot}` | Закреплённое условие. Для участников доступно с начала контеста. |

`visibility` принимает `PUBLIC` и `RESTRICTED`. Списки принимают `cursor` и `limit` (20 по умолчанию, до 100) и возвращают `items` и `next_cursor`. В конце списка `next_cursor = null`.

## Посылки

`POST /api/submissions` принимает исходник UTF-8 до 64 КиБ и заголовок `Idempotency-Key`.

```json
{
  "mode": "CONTEST",
  "contest_id": "5d1c9b9f-1055-4148-9098-e7af33096667",
  "contest_problem_id": "611482b3-2b46-4377-b098-cbf111a90786",
  "language": "PYTHON3",
  "source": "print(input())\n"
}
```

В режиме `PRACTICE` вместо ID контеста и слота передаём `problem_id`. После записи запуска и outbox возвращаем `202`.

```json
{
  "submission_id": "6187e905-46ae-49db-8572-cbf8117752bc",
  "status_url": "/api/submissions/6187e905-46ae-49db-8572-cbf8117752bc"
}
```

Тот же ключ и тело возвращают прежний ID. Если тело изменилось, ответ — `409 IDEMPOTENCY_CONFLICT`. После таймаута или `503` клиент повторяет запрос с тем же ключом.

`GET /api/submissions/{id}` возвращает владельцу `submission_id`, `status`, `verdict` при наличии и `revision` для контеста. Статусы — `QUEUED`, `JUDGED`, `INFRA_ERROR`. `GET /api/submissions` возвращает историю владельца, начиная с последних посылок.

## Таблица и перепроверка

| Метод | Запрос и результат |
|---|---|
| `GET /api/contests/{id}/standings` | Строки в порядке мест. В строке — место, список ID решённых задач контеста (`solved_problem_ids`), их число и штраф. В ответе — `revision`, `projection_seq`, `as_of`, `preliminary`. |
| `POST /api/contests/{id}/rejudges` | `contest_problem_id`, `problem_version_id`, `reason`, `Idempotency-Key` → `202` с `draft_revision`. Повтор возвращает ту же редакцию. `409`, если контест ещё идёт, проверки не завершены или черновик уже есть. |
| `GET /api/contests/{id}/rejudges/{revision}` | Организатор видит состояние черновика, ход проверки и число технических ошибок. |
| `POST /api/contests/{id}/rejudges/{revision}/publish` | `200` с опубликованной редакцией. `409`, если черновик ещё не готов, устарел или отменён. |
| `POST /api/contests/{id}/rejudges/{revision}/cancel` | Отменяет черновик. `409` для опубликованной редакции. |

## Ошибки

```json
{
  "code": "CONTEST_CLOSED",
  "message": "Время отправки решений закончилось",
  "request_id": "4cf67267-aeb9-473a-a432-1421b858fb91"
}
```

| Код | Причина |
|---|---|
| `400` / `413` / `422` | Формат, размер или значения полей. |
| `401` / `403` / `404` | Нет токена или доступа, ресурс не найден. |
| `409` | Конфликт ключа, состояния контеста или редакции. |
| `429` / `503` | Исчерпана квота или сервис временно недоступен. |

[Ошибки внутренних вызовов](grpc.md#ошибки-и-повторы)
