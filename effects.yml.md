`effects.yml` — это шаблоны эффектов, чтобы не дублировать одинаковые блоки в каждом титуле.

## Пример полного файла
```yml
templates:
  speed_boost:
    - type: potion
      effect: SPEED
      amplifier: 1
      ambient: false
      particles: true
      icon: true

  tank_hp:
    - type: max_health
      amount: 4.0

  vip_permissions:
    - type: permission
      nodes:
        - "example.fly"
        - "example.kit.vip"

  announce:
    - type: command
      on-activate:
        - "console:say {player} активировал титул {title_id}"
      on-deactivate:
        - "console:say {player} деактивировал титул {title_id}"
```

## Как использовать шаблон в titles.yml
```yml
effects:
  - template: speed_boost
  - template: announce
```

## Встроенные типы эффектов и параметры (подробно)

### `max_health`
Добавляет игроку максимальное здоровье, пока титул активен.

- `amount` — сколько добавить к максимуму HP.
  - `4.0` = +2 сердца
  - `10.0` = +5 сердец

Пример:
```yml
effects:
  - type: max_health
    amount: 4.0
```

---

### `potion`
Выдаёт эффект зелья игроку, пока титул активен.

- `effect` — тип эффекта (например `SPEED`, `HASTE`, `REGENERATION`).
- `amplifier` — уровень эффекта:
  - `0` = I
  - `1` = II
  - `2` = III
- `ambient` — атмосферный режим (`true/false`).
- `particles` — показывать частицы (`true/false`).
- `icon` — показывать иконку эффекта в инвентаре (`true/false`).

Пример:
```yml
effects:
  - type: potion
    effect: SPEED
    amplifier: 1
    ambient: false
    particles: true
    icon: true
```

Список эффектов:
- [Нажми! PotionEffectType (официально)](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionEffectType.html)

---

### `permission`
Выдает permission-ноды, пока титул активен.

- `nodes` — список прав, которые выдаются при активации и снимаются при деактивации/истечении титула.

Пример:
```yml
effects:
  - type: permission
    nodes:
      - "example.fly"
      - "example.kit.vip"
```

---

### `command`
Выполняет команды при включении и выключении титула.

- `on-activate` — список команд при активации.
- `on-deactivate` — список команд при деактивации.
- Поддержка префиксов:
  - `console:` — выполнить от консоли
  - `player:` — выполнить от игрока

Пример:
```yml
effects:
  - type: command
    on-activate:
      - "console:say {player} активировал титул {title_id}"
      - "console:lp user {player} parent addtemp vip 7d"
    on-deactivate:
      - "console:say {player} деактивировал титул {title_id}"
      - "console:lp user {player} parent remove vip"
```

---

### `mining_3x3`
Включает добычу 3x3, пока титул активен.

- `tools` — какими инструментами разрешено ломать 3x3.
- `worlds` — в каких мирах разрешено.
- `disabled-blocks` — какие блоки запрещено ломать этим эффектом.

Пример:
```yml
effects:
  - type: mining_3x3
    tools: [DIAMOND_PICKAXE, NETHERITE_PICKAXE, IRON_PICKAXE]
    worlds: [world, world_nether]
    disabled-blocks: [BEDROCK, END_PORTAL_FRAME, BARRIER]
```

Материалы для `tools` и `disabled-blocks`:
- [Нажми! Material (официально)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)

---

## Готовый пример с несколькими эффектами сразу
```yml
effects:
  - type: max_health
    amount: 4.0

  - type: potion
    effect: HASTE
    amplifier: 1
    ambient: false
    particles: true
    icon: true

  - type: permission
    nodes:
      - "example.mine.3x3"

  - type: command
    on-activate:
      - "console:say {player} включил шахтёрский титул"
    on-deactivate:
      - "console:say {player} выключил шахтёрский титул"

  - type: mining_3x3
    tools: [DIAMOND_PICKAXE, NETHERITE_PICKAXE]
    worlds: [world]
    disabled-blocks: [BEDROCK]
```

## Официальные ссылки
- [Нажми! PotionEffectType (Paper)](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionEffectType.html)
- [Нажми! Material (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)