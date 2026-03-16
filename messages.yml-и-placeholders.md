`messages.yml` — это все тексты плагина: ответы игрокам, ошибки, help, формат даты.

## Пример полного файла
```yml
messages:
  no-permission: "<#ff6b6b>У вас нет прав.</#ff6b6b>"
  only-player: "<#ff6b6b>Команда только для игрока.</#ff6b6b>"
  reload: "<#55efc4>ExtractTitles перезагружен.</#55efc4>"

  list: "<#74b9ff>Титулы:</#74b9ff> <#dfe6e9>{titles}</#dfe6e9>"
  no-titles: "нет доступных титулов"

  none-word: "нет"
  duration-forever: "навсегда"

  # Формат даты для {expire_at}
  expire-time-format: "dd.MM.yyyy HH:mm"

  title-not-found: "<#ff6b6b>Титул <white>{title}</white> не найден.</#ff6b6b>"
  activated: "<#55efc4>Титул <white>{title}</white> активирован.</#55efc4>"
  deactivated: "<#fdcb6e>Титул <white>{title}</white> деактивирован.</#fdcb6e>"

  buy-success: "<#55efc4>Вы купили титул <white>{title}</white>. Срок: <white>{duration}</white>.</#55efc4>"
  buy-failed: "<#ff6b6b>Покупка не удалась: <white>{reason}</white>.</#ff6b6b>"

  reason-title-not-found: "титул не найден"
  reason-disabled: "титул отключен"
  reason-no-permission: "нет прав"
  reason-requirement-not-met: "не выполнены условия"
  reason-already-owned: "титул уже куплен"
  reason-provider-unavailable: "экономика недоступна"
  reason-not-enough-funds: "недостаточно средств"
  reason-invalid-duration: "неверный вариант длительности"
  reason-error: "внутренняя ошибка"
  reason-unknown: "неизвестная ошибка"

  help-user:
    - "<gradient:#00c6ff:#0072ff><bold>ExtractTitles - Команды игрока</bold></gradient>"
    - "<#8be9fd>/titles</#8be9fd> <gray>- открыть меню титулов</gray>"
    - "<#8be9fd>/extracttitles buy <id></#8be9fd>"
    - "<#8be9fd>/extracttitles info <id></#8be9fd>"
    - "<#8be9fd>/extracttitles activate <id></#8be9fd>"
    - "<#8be9fd>/extracttitles deactivate</#8be9fd>"

  help-admin:
    - "<gradient:#00c6ff:#0072ff><bold>ExtractTitles - Команды администратора</bold></gradient>"
    - "<#8be9fd>/extracttitles list</#8be9fd>"
    - "<#8be9fd>/extracttitles reload</#8be9fd>"
    - "<#8be9fd>/extracttitles give <игрок> <id></#8be9fd>"
    - "<#8be9fd>/extracttitles remove <игрок> <id></#8be9fd>"
    - "<#8be9fd>/extracttitles granttemp <игрок> <id> <1d></#8be9fd>"
    - "<#8be9fd>/extracttitles clearactive <игрок></#8be9fd>"
    - "<#8be9fd>/extracttitles debug [игрок]</#8be9fd>"
```

## Что такое expire-time-format
`expire-time-format` определяет вид даты для `{expire_at}`.  
Примеры:
- `dd.MM.yyyy HH:mm` -> `16.03.2026 23:25`
- `yyyy-MM-dd HH:mm:ss` -> `2026-03-16 23:25:41`

Официально:
- [Нажми! DateTimeFormatter (Oracle)](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/format/DateTimeFormatter.html)

## Переменные в messages.yml
- `{title}` — имя титула
- `{player}` — имя игрока
- `{reason}` — причина ошибки
- `{duration}` — срок в человекочитаемом виде
- `{expire_at}` — дата окончания
- `{cost}` — цена
- `{purchase_options}` — варианты покупки
- `{titles}` — список титулов
- `{owned}` — число купленных титулов
- `{active}` — активный титул

## PlaceholderAPI
- `%extracttitles_active_title%` — выводит текущий активный титул игрока (формат титула для отображения).
- `%extracttitles_active_title_name%` — выводит `display-name` активного титула.
- `%extracttitles_active_title_raw%` — выводит `raw` активного титула.
- `%extracttitles_owned_count%` — сколько титулов у игрока уже куплено/выдано.
- `%extracttitles_total_count%` — сколько титулов всего доступно в плагине.
- `%extracttitles_active_title_or_none%` — активный титул, а если его нет — текст из `none-word` (например `нет`).
- `%extracttitles_active_title_or_blank%` — активный титул, а если его нет — пустая строка.
- `%extracttitles_has_title_<id>%` — есть ли у игрока конкретный титул (`true` / `false`), например `%extracttitles_has_title_warrior%`.
- `%extracttitles_title_expiry_<id>%` — дата окончания конкретного титула у игрока (для временного), для постоянного обычно навсегда/неограничено.
- `%extracttitles_title_remaining_<id>%` — сколько времени осталось у конкретного титула (например `6д. 4ч. 12мин.`), для постоянного — `навсегда`/`неограничено`.