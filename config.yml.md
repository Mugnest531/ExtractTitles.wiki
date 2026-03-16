# config.yml

`config.yml` задает общие правила работы плагина.

## Пример полного файла
```yml
purchase:
  # Глобальная валюта для покупки титулов
  # Возможные значения: PLAYERPOINTS или VAULT
  currency-provider: PLAYERPOINTS

placeholders:
  # Что показывать, когда активного титула нет
  none-word: "нет"

validation:
  # Раз в сколько секунд проверять истёкшие временные титулы
  expiry-check-interval-seconds: 30

menu:
  # Раз в сколько тиков обновлять открытое GUI-меню
  # 20 тиков = 1 секунда
  auto-refresh-ticks: 20
```
## Пояснение
* `purchase.currency-provider` —
  Выбирает, через какую экономику будут покупки титулов.
* `placeholders.none-word` —
  Слово для placeholder-вывода, когда титул не активен.
* `validation.expiry-check-interval-seconds` —
  Частота проверки истечения временных титулов.
* `menu.auto-refresh-ticks` —
  Частота обновления меню, чтобы таймеры не “висели”.