`tities.yml` — основной файл с титулами.

## Значения display-name, raw, visible
- `display-name` — главное красивое имя титула (в меню и сообщениях плагина).
- `raw` — второе имя титула для отображения в меню/чате внутри логики плагина (когда нужен отдельный стиль подписи).
- `visible` — формат отображения через placeholder-вывод (TAB, Scoreboard, Nametag, Hologram и т.д.).

## Пример полного файла
```yml
titles:
  warrior:
    display-name: "<gradient:#ff9f43:#ee5253><bold>Воин</bold></gradient>"
    raw: "<#ff9f43>[Воин]</#ff9f43>"
    visible: "<#ee5253>Воин</#ee5253>"
    description: "Бонус к максимальному здоровью."
    icon: NETHERITE_SWORD

    menu-icons:
      not-owned:
        material: BARRIER
        glow: false
      owned-inactive:
        material: NETHERITE_SWORD
        glow: false
      owned-active:
        material: NETHERITE_SWORD
        glow: true

    enabled: true

    purchase-options:
      permanent:
        enabled: true
        cost: 450
      temporary: {}

    effects:
      - type: max_health
        amount: 4.0

  alchemist:
    display-name: "<gradient:#a29bfe:#6c5ce7><bold>Алхимик</bold></gradient>"
    raw: "<#a29bfe>[Алхимик]</#a29bfe>"
    visible: "<#6c5ce7>Алхимик</#6c5ce7>"
    description: "Скорость при активном титуле."
    icon: BREWING_STAND

    menu-icons:
      not-owned:
        material: BARRIER
        glow: false
      owned-inactive:
        material: BREWING_STAND
        glow: false
      owned-active:
        material: BREWING_STAND
        glow: true

    enabled: true

    purchase-options:
      permanent:
        enabled: false
        cost: 0
      temporary:
        30d: 250

    effects:
      - type: potion
        effect: SPEED
        amplifier: 1
        ambient: false
        particles: true
        icon: true
```

## Длительности для временной покупки

Временные варианты **не ограничены только стандартным списком**.  
Вы сами задаёте их в `purchase-options.temporary` в формате:

`<число><единица>`

Поддерживаемые единицы:
- `h` — часы
- `d` — дни

Примеры корректных значений:
- `1h`
- `12h`
- `2d`
- `7d`
- `14d`
- `30d`
- `90d`

Пример в `titles.yml`:
```yml
purchase-options:
  permanent:
    enabled: false
    cost: 0
  temporary:
    6h: 80
    3d: 200
    14d: 650
```

80, 200, 650 — цена титула

## Материалы предметов
- [Нажми! Material (официально)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)