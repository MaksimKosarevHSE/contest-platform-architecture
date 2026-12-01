# Внутренний gRPC

Имя пакета — `contestplatform.v1`. Все вызовы унарные и идут по mTLS во внутренней сети.

| Получатель | Кто вызывает | Методы |
|---|---|---|
| Auth | Catalog, Contest, Submission | `ValidateAccessToken` возвращает ID пользователя и роли. |
| Catalog | Submission | `ResolvePracticeVersion` возвращает версию задачи для тренировки. |
| Catalog | Contest | `GetProblemVersion` возвращает манифест версии, `GetProblemStatement` — условие и примеры. |
| Contest | Submission | `AdmitSubmission` выдаёт допуск с временем и версией задачи. Повтор с тем же ID возвращает прежний допуск. `GetPublishedRevision` возвращает номер видимой редакции. |
| Submission | Contest | `ListVerdictChanges` отдаёт вердикты после `after_seq`. `PrepareRejudge`, `GetRejudgeProgress` и `CancelRejudge` управляют перепроверкой. |
| Submission | Оператор | `RetryInfraRun` запускает проверку заново после `INFRA_ERROR`. Повтор с тем же `expected_run_id` возвращает уже созданный запуск. |

`ListVerdictChanges` отдаёт записи по возрастанию `seq`. Размер страницы по умолчанию 100, максимум 500. При пустом ответе `next_cursor` остаётся равным `after_seq`.

Для `PrepareRejudge` сверяем число посылок и SHA-256 списка их ID. UUID сортируем, записываем строчными буквами и разделяем LF без завершающего перевода строки. Отмену сохраняем даже до начала подготовки. Последующий `PrepareRejudge` вернёт `CANCELLED`. При `SEALED` поле `sealed_through_seq` показывает, до какой записи Contest нужно прочитать журнал перед публикацией.

## Ошибки и повторы

| gRPC | HTTP | Что означает |
|---|---|---|
| `INVALID_ARGUMENT` | `400` / `422` | Ошибка в полях запроса. |
| `UNAUTHENTICATED` | `401` | Токен отсутствует, истёк, отозван или не прошёл проверку. |
| `PERMISSION_DENIED` / `NOT_FOUND` | `403` / `404` | Нет доступа или ресурс недоступен. |
| `FAILED_PRECONDITION` / `ALREADY_EXISTS` | `409` | Состояние или входные данные конфликтуют с сохранённой записью. |
| `DEADLINE_EXCEEDED` / `UNAVAILABLE` | `503` | Истекло время ожидания или сервис недоступен. |

У каждого вызова есть дедлайн. После таймаута повторяем только безопасные операции с тем же ID. У `AdmitSubmission` это `submission_id`, у `PrepareRejudge` — `draft_revision`. Идентификатор запроса передаётся в метаданных `x-request-id`.

Новым полям даём новые номера. Удалённые номера и имена резервируем. [Совместимость Protobuf](https://protobuf.dev/programming-guides/proto3/#updating)
