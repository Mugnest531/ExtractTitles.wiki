`messages.yml` contains all plugin text: player replies, errors, help, date/time formatting.

## Important duration keys (added)
- `duration-forever` — text for permanent ownership (`forever`)
- `duration-day-short` — day suffix (example `d.`)
- `duration-hour-short` — hour suffix (example `h.`)
- `duration-minute-short` — minute suffix (example `min.`)
- `duration-second-short` — second suffix (example `sec.`)

These keys are used in remaining-time output for menu/messages.

## Date format
`expire-time-format` controls `{expire_at}` format.

Examples:
- `dd.MM.yyyy HH:mm` -> `16.03.2026 23:25`
- `yyyy-MM-dd HH:mm:ss` -> `2026-03-16 23:25:41`

Official reference:
- [Click! DateTimeFormatter (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/format/DateTimeFormatter.html)

## Message placeholders
- `{title}` — title name
- `{player}` — player name
- `{reason}` — error reason
- `{duration}` — readable duration
- `{expire_at}` — expiry date/time
- `{cost}` — price
- `{purchase_options}` — purchase modes
- `{titles}` — title list
- `{owned}` — owned titles count
- `{active}` — active title

## PlaceholderAPI placeholders
- `%extracttitles_active_title%` — active title visible format
- `%extracttitles_active_title_name%` — active title `display-name`
- `%extracttitles_active_title_raw%` — active title `raw`
- `%extracttitles_owned_count%` — number of owned titles
- `%extracttitles_total_count%` — total available titles
- `%extracttitles_active_title_or_none%` — active title or `none-word`
- `%extracttitles_active_title_or_blank%` — active title or empty string
- `%extracttitles_has_title_<id>%` — ownership check (`true/false`)
- `%extracttitles_title_expiry_<id>%` — exact expiry date for title
- `%extracttitles_title_remaining_<id>%` — remaining duration for title

# menus.yml

`menus.yml` controls GUI layout: slots, navigation, card text, and styling.

## Main placeholders in menu
- `{balance}` — player balance from selected economy provider
- `{owned_total}` — owned/total format (example `2/5`)
- `{active}` — active title or fallback text
- `{active_expiry}` — active title remaining time / forever
- `{name}` — title card name
- `{title_id}` — internal title id (example `warrior`)
- `{description}` — title description
- `{cost}` — title price
- `{purchase_options}` — purchase mode text
- `{owned_expiry}` — ownership remaining time / forever
- `{line}` — decorative separator from `menu.cards.separator`

## Materials
- [Click! Material (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)