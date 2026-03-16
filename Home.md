# ExtractTitles — подробная вики

ExtractTitles — плагин титулов для Paper 1.21.x, где всё настраивается через YAML:
- покупка титулов (Vault / PlayerPoints)
- временные и постоянные титулы
- GUI меню `/titles`
- PlaceholderAPI
- эффекты титулов
- SQLite / MySQL

## Быстрый порядок настройки
1. Настрой `config.yml` (валюта, общие параметры)
2. Настрой `storage.yml` (SQLite или MySQL)
3. Настрой `messages.yml` (тексты, формат времени)
4. Настрой `menus.yml` (вид меню)
5. Настрой `titles.yml` (сами титулы)
6. Опционально настрой `effects.yml` (шаблоны эффектов)
7. Выполни `/extracttitles reload`

## Полезные ссылки
- Формат даты Java (`expire-time-format`) — [Нажми! Официальный DateTimeFormatter](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/format/DateTimeFormatter.html)
- MiniMessage формат — [Нажми! Официальная документация Paper](https://docs.papermc.io/adventure/minimessage/format)
- Материалы предметов — [Нажми! Официальный Material](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)
- Эффекты зелья — [Нажми! Официальный PotionEffectType](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionEffectType.html)
- PlaceholderAPI wiki — [Нажми! Официальная вики PlaceholderAPI](https://wiki.placeholderapi.com/)