# messages.yml

Файл отвечает за все сообщения плагина.

## Ключевые поля
- `expire-time-format` — формат даты истечения временного титула.
- `duration-forever` — текст для бессрочного титула.
- `help-user` — помощь для игрока.
- `help-admin` — помощь для администратора.
- `reason-*` — понятные причины ошибок.

## Переменные сообщений
- `{title}`
- `{player}`
- `{reason}`
- `{duration}`
- `{expire_at}`
- `{cost}`
- `{purchase_options}`
- `{owned}`
- `{active}`

## Как настраивать формат даты
`expire-time-format` использует шаблоны Java `DateTimeFormatter`.

Примеры:
- `dd.MM.yyyy HH:mm` → `16.03.2026 22:45`
- `yyyy-MM-dd HH:mm:ss` → `2026-03-16 22:45:03`
- `dd/MM HH:mm` → `16/03 22:45`

Официальная документация:
- https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/format/DateTimeFormatter.html
