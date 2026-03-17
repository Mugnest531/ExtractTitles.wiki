`storage.yml` defines where player/title data is stored.

## Full file example (SQLite + MySQL)
```yml
storage:
  # active type: SQLITE | MYSQL
  type: SQLITE

  sqlite:
    file: "extracttitles.db"

  mysql:
    host: "127.0.0.1"
    port: 3306
    database: "extracttitles"
    username: "root"
    password: "123456"
```

## How it works
- If `storage.type: SQLITE`, plugin uses local SQLite file.
- If `storage.type: MYSQL`, plugin uses MySQL connection settings.

## Recommendation
- Use SQLite for simple/single-server setups.
- Use MySQL for larger or multi-server setups.