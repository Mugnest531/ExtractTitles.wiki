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
## Пояснение
_`purchase.currency-provider`_
_Выбирает, через какую экономику будут покупки титулов._
_`placeholders.none-word`_
_Слово для placeholder-вывода, когда титул не активен._
_`validation.expiry-check-interval-seconds`_
_Частота проверки истечения временных титулов._
_`menu.auto-refresh-ticks`_
_Частота обновления меню, чтобы таймеры не “висели”._