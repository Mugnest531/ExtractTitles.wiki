messages.yml contains all plugin text: replies to players, errors, help, date format.

## Full file example
```yml
messages:
  no-permission: "<#ff6b6b>You do not have permission.</#ff6b6b>"
  only-player: "<#ff6b6b>This command can only be used by a player.</#ff6b6b>"
  reload: "<#55efc4>ExtractTitles reloaded.</#55efc4>"

  list: "<#74b9ff>Titles:</#74b9ff> <#dfe6e9>{titles}</#dfe6e9>"
  no-titles: "no available titles"

  none-word: "none"
  duration-forever: "forever"
  duration-day-short: "d."
  duration-hour-short: "h."
  duration-minute-short: "min."
  duration-second-short: "sec."

  # Date format for {expire_at}
  expire-time-format: "dd.MM.yyyy HH:mm"

  title-not-found: "<#ff6b6b>Title <white>{title}</white> not found.</#ff6b6b>"
  activated: "<#55efc4>Title <white>{title}</white> activated.</#55efc4>"
  deactivated: "<#fdcb6e>Title <white>{title}</white> deactivated.</#fdcb6e>"

  buy-success: "<#55efc4>You bought title <white>{title}</white>. Duration: <white>{duration}</white>.</#55efc4>"
  buy-failed: "<#ff6b6b>Purchase failed: <white>{reason}</white>.</#ff6b6b>"

  reason-title-not-found: "title not found"
  reason-disabled: "title disabled"
  reason-no-permission: "no permission"
  reason-requirement-not-met: "requirements not met"
  reason-already-owned: "title already owned"
  reason-provider-unavailable: "economy unavailable"
  reason-not-enough-funds: "not enough funds"
  reason-invalid-duration: "invalid duration option"
  reason-error: "internal error"
  reason-unknown: "unknown error"

  help-user:
    - "<gradient:#00c6ff:#0072ff><bold>ExtractTitles - Player Commands</bold></gradient>"
    - "<#8be9fd>/titles</#8be9fd> <gray>- open titles menu</gray>"
    - "<#8be9fd>/extracttitles buy <id></#8be9fd>"
    - "<#8be9fd>/extracttitles info <id></#8be9fd>"
    - "<#8be9fd>/extracttitles activate <id></#8be9fd>"
    - "<#8be9fd>/extracttitles deactivate</#8be9fd>"

  help-admin:
    - "<gradient:#00c6ff:#0072ff><bold>ExtractTitles - Administrator Commands</bold></gradient>"
    - "<#8be9fd>/extracttitles list</#8be9fd>"
    - "<#8be9fd>/extracttitles reload</#8be9fd>"
    - "<#8be9fd>/extracttitles give <player> <id></#8be9fd>"
    - "<#8be9fd>/extracttitles remove <player> <id></#8be9fd>"
    - "<#8be9fd>/extracttitles granttemp <player> <id> <1d></#8be9fd>"
    - "<#8be9fd>/extracttitles clearactive <player></#8be9fd>"
    - "<#8be9fd>/extracttitles debug [player]</#8be9fd>"
```

## What is expire-time-format
expire-time-format defines date format for {expire_at}.  
Examples:
- dd.MM.yyyy HH:mm -> 16.03.2026 23:25
- yyyy-MM-dd HH:mm:ss -> 2026-03-16 23:25:41

Official:
- [Click! Date format DateTimeFormatter (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/format/DateTimeFormatter.html)

## Variables in messages.yml
- {title} — title name
- {player} — player name
- {reason} — error reason
- {duration} — human-readable duration
- {expire_at} — expiration date
- {cost} — price
- {purchase_options} — purchase options
- {titles} — list of titles
- {owned} — number of owned titles
- {active} — active title

## PlaceholderAPI
- %extracttitles_active_title% — shows player’s current active title (display format).
- %extracttitles_active_title_name% — shows active title display-name.
- %extracttitles_active_title_raw% — shows active title raw.
- %extracttitles_owned_count% — how many titles the player has bought/granted.
- %extracttitles_total_count% — how many titles are available in plugin.
- %extracttitles_active_title_or_none% — active title, and if absent — text from none-word (for example none).
- %extracttitles_active_title_or_blank% — active title, and if absent — empty string.
- %extracttitles_has_title_<id>% — whether player has a specific title (true / false), for example %extracttitles_has_title_warrior%.
- %extracttitles_title_expiry_<id>% — expiry date of specific title (for temporary), for permanent usually forever/unlimited.
- %extracttitles_title_remaining_<id>% — remaining time for specific title (for example 6d. 4h. 12min.), for permanent — forever/unlimited.