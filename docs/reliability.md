# Масштабирование и отказоустойчивость

## Развёртывание

```mermaid
flowchart TB
    Client["Браузер"] -->|HTTPS| LB["L7-балансер · app и auth"]
    subgraph Region["Один регион, несколько зон"]
        Apps["Реплики Auth, Catalog, Contest и Submission<br/>HTTP на входе, gRPC внутри"]
        PG[("HA PostgreSQL<br/>основной узел и резервные реплики")]
        Queue["RabbitMQ · три узла quorum"]
        Pool["Judging Service · 4 pod × 6 слотов"]
        Obj[("Приватное S3")]
        Cache[("Redis · кэш чтения")]
    end
    LB --> Apps
    Apps -->|Свои базы и роли| PG
    Apps -->|Условия и рейтинг| Cache
    Apps -->|Публикация пакетов Catalog| Obj
    Apps -->|Задания из outbox Submission| Queue
    Queue -->|Push результата в Submission| Apps
    Queue -->|Push задания| Pool
    Pool -->|Результат| Queue
    Pool -->|Чтение версии пакета| Obj
```

[Схема развёртывания в SVG](diagrams/deployment.svg)

| Что | Как размещаем |
|---|---|
| HTTP API | По два pod’а Auth, Catalog, Contest и Submission в разных зонах. Запросы направляем на доступные реплики. |
| PostgreSQL | Основной узел и две реплики, по одному узлу в каждой из трёх зон. |
| RabbitMQ | Три узла в разных зонах. Очередь работает, пока доступны два из трёх. |
| Judging Service | Четыре pod’а на разных узлах Kubernetes, по шесть слотов во внутреннем пуле каждого pod’а. |

Все четыре базы размещаем в одном кластере PostgreSQL с синхронной репликацией. PostgreSQL подтверждает запись после её сохранения на основном узле и одной из реплик. При отказе основного узла реплика с подтверждёнными записями становится основной, и сервисы подключаются к ней. [ADR про развёртывание](adr/008-deployment.md)
