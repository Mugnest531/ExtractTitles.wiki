effects.yml contains effect templates so you do not duplicate identical blocks in every title.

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

## How to use template in titles.yml
```yml
effects:
  - template: speed_boost
  - template: announce
```

## Built-in effect types and parameters (detailed)

### max_health
Adds maximum health to player while title is active.

- amount — how much to add to max HP.
  - 4.0 = +2 hearts
  - 10.0 = +5 hearts

Example:
```yml
effects:
  - type: max_health
    amount: 4.0
```

---

### potion
Applies a potion effect to player while title is active.

- effect — effect type (for example SPEED, HASTE, REGENERATION).
- amplifier — effect level:
  - 0 = I
  - 1 = II
  - 2 = III
- ambient — ambient mode (true/false).
- particles — show particles (true/false).
- icon — show effect icon in inventory (true/false).

Example:
```yml
effects:
  - type: potion
    effect: SPEED
    amplifier: 1
    ambient: false
    particles: true
    icon: true
```

Effects list:
- [Click! PotionEffectType (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/potion/PotionEffectType.html)

---

### permission
Grants permission nodes while title is active.

- nodes — list of permissions granted on activate and removed on deactivate/expiry.

Example:
```yml
effects:
  - type: permission
    nodes:
      - "example.fly"
      - "example.kit.vip"
```

---

### command
Runs commands when title is enabled/disabled.

- on-activate — list of commands on activate.
- on-deactivate — list of commands on deactivate.
- Prefix support:
  - console: — execute as console
  - player: — execute as player

Example:
```yml
effects:
  - type: command
    on-activate:
      - "console:say {player} activated title {title_id}"
      - "console:lp user {player} parent addtemp vip 7d"
    on-deactivate:
      - "console:say {player} deactivated title {title_id}"
      - "console:lp user {player} parent remove vip"
```

---

### mining_3x3
Enables 3x3 mining while title is active.

- tools — tools allowed for 3x3 mining.
- worlds — worlds where it is allowed.
- disabled-blocks — blocks that cannot be broken by this effect.

Example:
```yml
effects:
  - type: mining_3x3
    tools: [DIAMOND_PICKAXE, NETHERITE_PICKAXE, IRON_PICKAXE]
    worlds: [world, world_nether]
    disabled-blocks: [BEDROCK, END_PORTAL_FRAME, BARRIER]
```

Materials for tools and disabled-blocks:
- [Click! Material (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)

---

## Ready example with several effects at once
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
      - "console:say {player} enabled miner title"
    on-deactivate:
      - "console:say {player} disabled miner title"

  - type: mining_3x3
    tools: [DIAMOND_PICKAXE, NETHERITE_PICKAXE]
    worlds: [world]
    disabled-blocks: [BEDROCK]
```

## Official links
- [Click! PotionEffectType (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/potion/PotionEffectType.html)
- [Click! Material (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)