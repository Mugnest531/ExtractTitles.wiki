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

## Встроенные типы эффектов и параметры
- `max_health`
  - `amount`
- `potion`
  - `effect`, `amplifier`, `ambient`, `particles`, `icon`
- `permission`
  - `nodes`
- `command`
  - `on-activate`, `on-deactivate`
- `mining_3x3`
  - `tools`, `worlds`, `disabled-blocks`

## Официальные ссылки
- [Нажми! PotionEffectType (Paper)](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionEffectType.html)
- [Нажми! Material (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)