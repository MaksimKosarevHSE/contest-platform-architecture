# Контракты

| Граница | Контракт |
|---|---|
| Браузер → NGINX → HTTP API | [Маршруты, поля, ошибки и примеры](http.md) |
| Между Auth, Catalog, Contest и Submission | [Методы gRPC, ошибки и повторы](grpc.md) |
| Submission ↔ Judging Service | [Очереди, сообщения AMQP и подтверждения](amqp.md) |
| Catalog и Judging Service → S3 | [Ссылка и содержимое тестового пакета](amqp.md#пакет-тестов) |

ID передаются строками UUID. Время в HTTP и AMQP — UTC по RFC 3339, в gRPC — `google.protobuf.Timestamp`. В журналах связываем запросы по `request_id`, а проверки — по `submission_id` и `run_id`. Пароли, токены, исходники и тесты в журналы не пишем.
