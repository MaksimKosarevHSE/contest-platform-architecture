# Сценарии

## Вход и защищённый запрос

```mermaid
sequenceDiagram
    actor B as Браузер
    participant N as NGINX
    participant A as Auth Service
    participant S as Submission
    participant D as PostgreSQL Auth
    B->>N: POST /auth/login на auth.contest.example
    N->>A: HTTP-запрос входа
    A->>D: Читает аккаунт из PostgreSQL
    A-->>N: 200 с access token
    N-->>B: 200 с access token
    B->>N: POST /api/submissions с Bearer token
    N->>S: HTTP-запрос посылки
    S->>A: gRPC ValidateAccessToken
    A->>D: Проверяет отзыв по jti и читает права аккаунта
    alt Токен действителен
        A-->>S: user_id и роли
        Note over S: Продолжает приём посылки
    else Токен отозван или просрочен
        A-->>S: UNAUTHENTICATED
        S-->>N: 401
        N-->>B: 401
    end
```

[Вход и запрос в SVG](diagrams/login.svg)

Браузер держит токен в памяти. После истечения токена нужно войти заново. При нажатии «Выйти» браузер отправляет `POST /auth/logout`. Auth сохраняет отзыв и отклоняет этот токен при следующих проверках. Запрос, который уже прошёл проверку, может завершиться. [Внешний API](contracts/http.md), [срок действия и отзыв](data.md#выпуск-и-отзыв-токенов)

## Приём и проверка посылки

```mermaid
sequenceDiagram
    actor B as Браузер
    participant S as Submission
    participant C as Contest
    participant P as PostgreSQL Submission
    participant R as RabbitMQ
    participant W as Judging Service
    B->>S: POST /api/submissions с Idempotency-Key через NGINX
    S->>P: Сохраняет исходник и устойчивый ID
    S->>C: Проверить допуск посылки по gRPC
    C->>C: Сохраняет время допуска
    C-->>S: Время допуска и версия задачи
    S->>P: Коммит JudgeRun и outbox
    S-->>B: 202 с submission_id
    S->>R: Relay публикует CheckSubmission в judge.jobs
    R-->>S: Publisher confirm
    R->>W: Доставляет задание
    W->>W: Проверка во внутреннем пуле
    W->>R: Публикует JudgeResult в judge.results
    R-->>W: Publisher confirm
    W->>R: ACK задания
    R->>S: Доставляет JudgeResult
    S->>P: Коммит вердикта и записи изменения
    S->>R: ACK результата
    B->>S: GET /api/submissions/{id} через NGINX
    S-->>B: Статус и вердикт
```

[Приём и проверка посылки в SVG](diagrams/submission-and-judge.svg)

Contest проверяет, зарегистрирован ли участник и открыта ли отправка решений. Если всё в порядке, он сохраняет ID посылки, время её приёма и версию задачи. Если Submission не дождался ответа от Contest, браузер может получить `503`. Браузер повторяет отправку с тем же `Idempotency-Key`, а Submission спрашивает Contest про тот же `submission_id`. Если Contest успел записать, что посылка поступила вовремя, он подтверждает это и после дедлайна. Если записи нет и время вышло, посылку отклоняют.

Judging Service принимает задание, передаёт его в свой пул и публикует вердикт. При сбое одного экземпляра RabbitMQ может выдать задание другому.

На тренировке Submission берёт версию задачи у Catalog, а вердикт остаётся в личной истории. Если брокер недоступен, принятое задание ждёт в outbox. [Контракт очередей](contracts/amqp.md)
