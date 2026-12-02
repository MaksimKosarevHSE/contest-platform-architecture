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
