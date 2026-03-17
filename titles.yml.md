`titles.yml` is the main file where all titles are created and configured.

## One title structure
```yml
titles:
  <title_id>:
    display-name: "<...>"
    raw: "<...>"
    visible: "<...>"
    description: "..."
    icon: MATERIAL_NAME

    menu-icons:
      not-owned:
        material: MATERIAL_NAME
        glow: false
      owned-inactive:
        material: MATERIAL_NAME
        glow: false
      owned-active:
        material: MATERIAL_NAME
        glow: true

    enabled: true

    purchase-options:
      permanent:
        enabled: true
        cost: 450
      temporary:
        7d: 250

    effects:
      - type: ...
```

## Field meanings
- `display-name` — primary styled title name (menu + plugin messages)
- `raw` — secondary styled title name for internal/menu/chat outputs
- `visible` — placeholder display format for TAB/Scoreboard/Nametags/Holograms
- `description` — description shown in menu card
- `icon` — base icon material
- `menu-icons` — icon + glow per state
- `enabled` — title on/off
- `purchase-options.permanent` — permanent purchase mode
- `purchase-options.temporary` — timed purchases

## Temporary purchase format
Left side = duration key, right side = price.

Example:
```yml
temporary:
  6h: 80
  3d: 200
  14d: 650
```

Supported duration units:
- `s` — seconds
- `m` — minutes
- `h` — hours
- `d` — days

Examples:
- `30m`
- `12h`
- `2d`
- `7d`
- `30d`
- `90d`

## Effects
`effects` supports:
- Built-in effects (`max_health`, `potion`, `permission`, `command`, `mining_3x3`)
- Templates from `effects.yml`

Template usage:
```yml
effects:
  - template: speed_boost
```

## Official links
- [Click! Material (official)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)
- [Click! PotionEffectType (official)](https://jd.papermc.io/paper/1.21.1/org/bukkit/potion/PotionEffectType.html)
- [Click! MiniMessage format (official)](https://docs.papermc.io/adventure/minimessage/format)