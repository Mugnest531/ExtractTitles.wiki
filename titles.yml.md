# titles.yml

Титулы настраиваются в `titles.<id>`.

## Основные поля
- `display-name` — красивое имя титула
- `raw` — сырой формат
- `visible` — формат для вывода в других плагинах
- `description` — описание
- `icon` — базовая иконка
- `menu-icons.*` — иконки по состояниям
- `enabled` — включен/выключен
- `purchase-options.permanent.*` — покупка навсегда
- `purchase-options.temporary.*` — покупка на время
- `effects` — эффекты титула

## Простой понятный пример
```yml
titles:
  fisher:
    display-name: "<gradient:#4facfe:#00f2fe><bold>Рыбак</bold></gradient>"
    raw: "<#4facfe>[Рыбак]</#4facfe>"
    visible: "<#4facfe>[Рыбак]</#4facfe>"
    description: "Небольшой бонус скорости."
    icon: FISHING_ROD
    menu-icons:
      not-owned:
        material: BARRIER
        glow: false
      owned-inactive:
        material: FISHING_ROD
        glow: false
      owned-active:
        material: FISHING_ROD
        glow: true
    enabled: true
    purchase-options:
      permanent:
        enabled: true
        cost: 300
      temporary: {}
    effects:
      - type: potion
        effect: SPEED
        amplifier: 0
        ambient: false
        particles: true
        icon: true
