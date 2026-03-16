`storage.yml` определяет, где хранить данные игроков и титулов.

## Пример полного файла (с SQLite и MySQL настройками)
```yml
storage:
  # active type: sqlite | mysql
  type: sqlite

sqlite:
  file: "extracttitles.db"

mysql:
  host: "127.0.0.1"
  port: 3306
  database: "extracttitles"
  username: "root"
  password: "123456"
  ssl: false
```

## Как работает
- Если `storage.type: sqlite`, используется локальный файл `sqlite.file`.
- Если `storage.type: mysql`, используются параметры из блока `mysql`.

## Рекомендация
- Для обычного сервера проще и быстрее стартовать с SQLite.
- Для крупных проектов и нескольких серверов используй MySQL.