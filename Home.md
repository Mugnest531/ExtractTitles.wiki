ExtractTitles is a titles plugin for Paper 1.21.x with GUI, purchases via Vault/PlayerPoints, temporary and permanent titles, PlaceholderAPI, and an effect system.

## What can be configured
- config.yml — general plugin logic
- storage.yml — SQLite/MySQL database
- messages.yml — messages, help, date format, error reasons
- menus.yml — menu appearance
- titles.yml — titles themselves, prices, durations, effects
- effects.yml — effect templates

## Configuration order
1. Configure config.yml
2. Configure storage.yml
3. Configure messages.yml
4. Configure menus.yml
5. Configure titles.yml
6. If needed, configure effects.yml
7. Run /extracttitles reload

## Official links
- [Click! Date format DateTimeFormatter (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/format/DateTimeFormatter.html)
- [Click! MiniMessage format (Paper)](https://docs.papermc.io/adventure/minimessage/format)
- [Click! Material (Paper API)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)
- [Click! PotionEffectType (Paper API)](https://jd.papermc.io/paper/1.21.1/org/bukkit/potion/PotionEffectType.html)
- [Click! PlaceholderAPI Wiki](https://wiki.placeholderapi.com/)