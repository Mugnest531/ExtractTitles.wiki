storage.yml defines where player and title data is stored.

## Full file example (with SQLite and MySQL settings)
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

## How it works
- If storage.type: sqlite, the local sqlite.file is used.
- If storage.type: mysql, parameters from the mysql block are used.

## Recommendation
- For a regular server, it is easier and faster to start with SQLite.
- For large projects and multiple servers, use MySQL.