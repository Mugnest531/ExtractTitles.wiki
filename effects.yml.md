`effects.yml` contains reusable effect templates, so you don't duplicate long effect blocks in each title.

## Full file example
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
        - "console:say {player} activated title {title_id}"
      on-deactivate:
        - "console:say {player} deactivated title {title_id}"
```

## Use template in titles.yml
```yml
effects:
  - template: speed_boost
  - template: announce
```

## Built-in effect types (detailed)

### `max_health`
Adds max health while title is active.
- `amount` — extra max health value (`4.0` = +2 hearts)

### `potion`
Applies potion effect while title is active.
- `effect` — potion effect type (`SPEED`, `HASTE`, `REGENERATION`, etc.)
- `amplifier` — level (`0` = I, `1` = II, `2` = III)
- `ambient` — ambient flag (`true/false`)
- `particles` — particles visible (`true/false`)
- `icon` — inventory icon visible (`true/false`)

### `permission`
Grants permission nodes while title is active.
- `nodes` — list of permission nodes

### `command`
Runs commands when activating/deactivating title.
- `on-activate` — commands on activate
- `on-deactivate` — commands on deactivate
- Prefixes:
- `console:` execute as console
- `player:` execute as player

### `mining_3x3`
Enables 3x3 mining while title is active.
- `tools` — allowed tools
- `worlds` — allowed worlds
- `disabled-blocks` — blocked materials

## Official links
- [Click! PotionEffectType (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/potion/PotionEffectType.html)
- [Click! Material (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)