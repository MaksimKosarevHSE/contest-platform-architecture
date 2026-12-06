# C4 · Компоненты Submission Service

```mermaid
flowchart TB
    Edge["NGINX"] -->|Публичный HTTP API| Http
    Contest["Contest Service"] -->|gRPC · вердикты и перепроверка| Rpc
    subgraph Sub["Submission Service"]
        Http["Публичный HTTP API"]
        Rpc["Внутренний gRPC API"]
        Intake["Приём посылок и планирование запусков"]
        Relay["Outbox Relay"]
        Result["Обработчик результатов"]
        Http -->|Принимает посылку| Intake
        Rpc -->|Планирует перепроверку или повтор| Intake
    end
    Http -->|gRPC · проверка токена| Auth["Auth Service"]
    Intake -->|gRPC · допуск| Contest
    Http -->|gRPC · опубликованная редакция| Contest
    Intake -->|gRPC · версия тренировки| Catalog["Problem Catalog"]
    Http -->|Читает посылку и вердикт| Db[("PostgreSQL Submission")]
    Rpc -->|Читает журнал вердиктов| Db
    Intake -->|Записывает запуск и outbox| Db
    Relay -->|Читает outbox и отмечает доставку| Db
    Relay -->|Публикует с подтверждением| Jobs["RabbitMQ · judge.jobs"]
    Results["RabbitMQ · judge.results"] -->|Доставляет результат| Result
    Result -->|Применяет вердикт и дописывает изменение| Db
```

[Диаграмма в SVG](../diagrams/c4-submission.svg)

- HTTP API принимает посылки и отдаёт их статус. gRPC API отдаёт Contest вердикты и принимает запросы на перепроверку.
- Приём сохраняет запуск вместе с outbox. Relay отправляет задание, когда RabbitMQ доступен.
- Обработчик результатов обновляет текущий запуск и дописывает вердикт в журнал.

Contest берёт вердикты из журнала Submission. Submission читает номер опубликованной редакции у Contest. Каждый вызов заканчивается чтением своей базы. [Применение вердикта](04-apply-verdict.md), [контракты gRPC](../contracts/grpc.md)
