# C4 · Контейнеры

```mermaid
flowchart TB
    User["Участник, автор,<br/>организатор"] -->|HTTPS| Edge
    subgraph Platform["Платформа контестов и задач"]
        Edge["NGINX<br/>L7-балансер"]
        UI["Web UI<br/>веб-клиент"]
        Auth["Auth Service<br/>вход и токены"]
        subgraph Domain["Доменные сервисы"]
            Catalog["Problem Catalog<br/>задачи и версии"]
            Contest["Contest Service<br/>допуск и рейтинг"]
            Submission["Submission Service<br/>посылки и вердикты"]
        end
        Pg[("PostgreSQL<br/>четыре базы и роли")]
        Cache[("Redis<br/>каталог и рейтинг")]
        S3[("Приватное S3<br/>тестовые пакеты")]
        subgraph Broker["RabbitMQ"]
            Jobs["judge.jobs"]
            Results["judge.results"]
        end
        Worker["Judging Service<br/>проверка посылок"]
        Sandbox["microVM<br/>компиляция и тесты"]
    end
    Edge -->|app · статика| UI
    Edge -->|auth · HTTP| Auth
    Edge -->|app · REST| Domain
    Domain -->|gRPC · проверка токена| Auth
    Contest & Submission -->|gRPC · задачи и версии| Catalog
    Contest <-->|gRPC · допуск, рейтинг, перепроверка| Submission
    Auth & Domain -->|SQL · своя база| Pg
    Domain -->|Кэш Catalog и Contest| Cache
    Catalog -->|Публикует пакет| S3
    Submission -->|AMQP · outbox| Jobs
    Jobs -->|AMQP push| Worker
    Worker -->|AMQP · результат| Results
    Results -->|AMQP push| Submission
    Worker -->|Читает версию пакета| S3
    Worker -->|Код и вход теста| Sandbox

    classDef service fill:#eaf1fa,stroke:#7796bb,color:#182b45
    classDef store fill:#f1f3f5,stroke:#a1aab4,color:#263342
    classDef judge fill:#f9f1e2,stroke:#c49b63,color:#3d2c19
    class Edge,UI,Auth,Catalog,Contest,Submission service
    class Pg,Cache,S3 store
    class Jobs,Results,Worker,Sandbox judge
    style Platform fill:#fbfcfe,stroke:#bac6d5
    style Domain fill:#f6f9fd,stroke:#bdcada
    style Broker fill:#fffaf0,stroke:#d9bd92
```

[Диаграмма в SVG](../diagrams/c4-containers.svg)

NGINX направляет `auth.contest.example` в Auth. На `app.contest.example` он отдаёт интерфейс и направляет запросы в Catalog, Contest и Submission. Эти четыре сервиса общаются по gRPC.

| Сервис | За что отвечает |
|---|---|
| Auth | Аккаунты, выдача и отзыв токенов. |
| Catalog | Условия задач, версии и публикация тестов в S3. |
| Contest | Расписание, регистрация, допуск и рейтинг. |
| Submission | Исходники, отправка заданий и приём вердиктов. |
| Judging Service | Проверка кода в песочнице. Получает задания и отправляет результаты через RabbitMQ. |

Judging Service развёртывается как Deployment в Kubernetes. В каждом pod’е сервис читает RabbitMQ, передаёт задания в свой пул и публикует полученные вердикты. [Устройство среды проверки](../adr/007-sandbox.md#решение)

[Границы сервисов](../adr/001-service-boundaries.md), [данные и кэши](../data.md)
