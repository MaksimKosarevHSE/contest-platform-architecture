# C4 · Код применения вердикта

```mermaid
classDiagram
    class ResultConsumer {
        +onDelivery(delivery)
        -decodeAndValidate(delivery)
    }
    class ApplyJudgeResult {
        +execute(result) ApplyOutcome
    }
    class JudgeResult {
        +messageId
        +submissionId
        +runId
        +revision
        +verdict
    }
    class ResultStore {
        <<interface>>
        +applyCurrent(result) ApplyOutcome
    }
    class PostgresResultStore {
        +applyCurrent(result) ApplyOutcome
    }
    class ApplyOutcome {
        <<enumeration>>
        APPLIED
        DUPLICATE
        STALE
        CONFLICT
        UNKNOWN_RUN
    }
    ResultConsumer --> ApplyJudgeResult : передаёт проверенное сообщение
    ApplyJudgeResult --> JudgeResult : читает результат
    ApplyJudgeResult --> ResultStore : применяет атомарно
    PostgresResultStore ..|> ResultStore
    ResultStore --> ApplyOutcome : возвращает исход операции
```

[Диаграмма в SVG](../diagrams/c4-verdict.svg)

Обработчик сверяет `run_id`, версию пакета и образ. Одной транзакцией сохраняет вердикт и запись для рейтинга. Результат старого запуска не может перезаписать новый.

| Что пришло | Что делаем |
|---|---|
| Новый вердикт | Сохраняем и подтверждаем доставку после коммита. |
| Дубль или результат старого запуска | Подтверждаем доставку. |
| Другой вердикт для уже завершённого запуска | Записываем конфликт и подтверждаем доставку. |
| Неизвестный запуск или ошибка формата | Отправляем в `judge.results.dlq`. |
| Ошибка базы | Оставляем сообщение неподтверждённым. |

Действительный результат может заменить `INFRA_ERROR` того же запуска до ручного повтора или закрытия черновика. [Контракт RabbitMQ](../contracts/amqp.md)
