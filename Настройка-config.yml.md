# Настройка config.yml

Этот файл задаёт общую логику плагина: валюта, обновления, проверки.

## Пример, как должен выглядеть файл
```yml
purchase:
  currency-provider: PLAYERPOINTS

placeholders:
  none-word: "нет"

validation:
  expiry-check-interval-seconds: 30

menu:
  auto-refresh-ticks: 20
