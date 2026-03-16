# ExtractTitles

ExtractTitles — плагин титулов для Paper 1.21.x с GUI, покупкой через Vault/PlayerPoints, временными и постоянными титулами, PlaceholderAPI и системой эффектов.

## Что можно настроить
- `config.yml` — общая логика плагина
- `storage.yml` — база данных SQLite/MySQL
- `messages.yml` — сообщения, help, формат даты, причины ошибок
- `menus.yml` — внешний вид меню
- `titles.yml` — сами титулы, цены, сроки, эффекты
- `effects.yml` — шаблоны эффектов

## Порядок настройки
1. Настрой `config.yml`
2. Настрой `storage.yml`
3. Настрой `messages.yml`
4. Настрой `menus.yml`
5. Настрой `titles.yml`
6. При необходимости настрой `effects.yml`
7. Выполни `/extracttitles reload`

## Официальные ссылки
- [Нажми! Формат даты DateTimeFormatter (Oracle)](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/format/DateTimeFormatter.html)
- [Нажми! Формат MiniMessage (Paper)](https://docs.papermc.io/adventure/minimessage/format)
- [Нажми! Material (Paper API)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)
- [Нажми! PotionEffectType (Paper API)](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionEffectType.html)
- [Нажми! PlaceholderAPI Wiki](https://wiki.placeholderapi.com/)