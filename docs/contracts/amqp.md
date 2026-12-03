# RabbitMQ и тестовые пакеты

## Очереди и сообщения

| Очередь | Кто отправляет и кто получает | Сообщение |
|---|---|---|
| `judge.jobs` | Submission → Judging Service | `CheckSubmission`. Исходник в `source` (до 64 КиБ), `language`, `problem_version_id`, `runtime_image_digest`, `limits` и ссылка `artifact` на пакет. |
| `judge.results` | Judging Service → Submission | `JudgeResult`. Версия задачи, хеш пакета и образа, метрики при наличии и `verdict` со значением `AC`, `WA`, `CE`, `RE`, `TLE`, `MLE`, `OLE` или `INFRA_ERROR`. |

Оба сообщения передаются в JSON с полями `type`, `schema_version`, `message_id`, `submission_id`, `run_id` и `revision`. Для тренировки `revision = 0`. Заголовок `x-request-id` связывает задание и результат с исходным запросом.

## Как проходит проверка

1. Submission записывает запуск и сообщение в outbox одной транзакцией. Relay публикует задание в `judge.jobs` и отмечает его отправленным после подтверждения маршрутизации брокером.
2. Judging Service получает задание из `judge.jobs` и передаёт его во внутренний пул. Число неподтверждённых заданий на экземпляр ограничено размером пула. Сервис публикует `JudgeResult` в `judge.results` и подтверждает исходное задание, когда брокер подтвердил публикацию.
3. Submission сохраняет вердикт для текущего `run_id` и подтверждает результат после коммита. Повторная доставка может запустить проверку ещё раз, но тот же вердикт применяется один раз.

Обе рабочие очереди — quorum queues. При обрыве связи RabbitMQ может выдать неподтверждённое сообщение повторно. Сообщения с ошибкой схемы или исчерпанным лимитом доставок отправляются в `judge.jobs.dlq` или `judge.results.dlq`. [Подтверждения RabbitMQ](https://www.rabbitmq.com/docs/confirms), [quorum queues и DLQ](https://www.rabbitmq.com/docs/quorum-queues)

Если S3 или песочница временно недоступны, исполнитель делает один короткий повтор в рамках задания. Если сбой сохраняется, Submission получает `INFRA_ERROR`. Оператор может повторить проверку с новым `run_id`.

## Пакет тестов

Пакет лежит в приватном S3. В задании указаны `object_key`, `version_id`, `sha256` и `format_version`. Версия 1 — ZIP с `manifest.json`, где перечислены входы и ожидаемые ответы в порядке проверки.

```json
{
  "format_version": 1,
  "tests": [
    {"input": "tests/001.in", "expected": "tests/001.out"},
    {"input": "tests/002.in", "expected": "tests/002.out"}
  ]
}
```

Catalog проверяет архив перед публикацией. Исполнитель в Judging Service сверяет SHA-256 и сравнивает вывод с эталоном вне песочницы. Сравнение идёт по токенам, разделённым пробельными символами ASCII.
