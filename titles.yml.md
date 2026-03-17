tities.yml is the main file where all titles are created and configured.

## Full structure of one title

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

---

## What each parameter means

### titles
Root section for all titles.

### <title_id>
Internal title ID. Used in:
- commands (/extracttitles buy <id>)
- placeholder checks (%extracttitles_has_title_<id>%)

ID examples: warrior, miner, alchemist.

---

### display-name
Main beautiful title name.
Used in plugin menu and messages.

### raw
Secondary title name for internal display in menu/chat logic when a separate signature style is needed.

### visible
Title format for placeholder output to external plugins:
- TAB
- Scoreboard
- Nametag
- Hologram

---

### description
Title description shown in menu card ({description}).

### icon
Base material icon of title.

Materials list:
- Click! Material (official)

---

### menu-icons
Title icons in menu by state.

#### menu-icons.not-owned
State when title is not bought.
- material — item to display
- glow — enable shimmer (true/false)

#### menu-icons.owned-inactive
State when title is bought but not activated.
- material
- glow

#### menu-icons.owned-active
State when title is bought and active.
- material
- glow

---

### enabled
Whether title is enabled in system:
- true — title available
- false — title disabled

---

### purchase-options
Purchase options block.

#### purchase-options.permanent
Permanent purchase.
- enabled — enable/disable permanent purchase
- cost — permanent purchase price

#### purchase-options.temporary
Timed purchase.
Format:
- left side: purchase duration (1h, 7d, 30d)
- right side: price for that duration

Example:
```yml
temporary:
  6h: 80
  3d: 200
  14d: 650
```

Supported duration units:
- h — hours
- d — days

Examples:
- 1h
- 12h
- 2d
- 7d
- 30d
- 90d

---

### effects
List of effects that work while title is active.

You can specify:
- built-in effects (type: max_health, potion, permission, command, mining_3x3)
- or a template from effects.yml:
```yml
effects:
  - template: speed_boost
```

---

## Full clear example (2 titles)

```yml
titles:
  warrior:
    display-name: "<gradient:#ff9f43:#ee5253><bold>Warrior</bold></gradient>"
    raw: "<#ff9f43>[Warrior]</#ff9f43>"
    visible: "<#ee5253>Warrior</#ee5253>"
    description: "Bonus to maximum health."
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
    display-name: "<gradient:#a29bfe:#6c5ce7><bold>Alchemist</bold></gradient>"
    raw: "<#a29bfe>[Alchemist]</#a29bfe>"
    visible: "<#6c5ce7>Alchemist</#6c5ce7>"
    description: "Speed while title is active."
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

---

## How to create your own title=

1. Copy any title block from example.
2. Rename ID (warrior -> fisher).
3. Change display-name, raw, visible, description.
4. Set icon and menu-icons materials.
5. Choose purchase mode:
   - permanent (permanent.enabled: true)
   - or timed (temporary: 7d: 300)
6. Add effects.
7. Run /extracttitles reload.

Minimal custom title example:
```yml
titles:
  fisher:
    display-name: "<gradient:#4facfe:#00f2fe><bold>Fisher</bold></gradient>"
    raw: "<#4facfe>[Fisher]</#4facfe>"
    visible: "<#00f2fe>Fisher</#00f2fe>"
    description: "Small speed bonus."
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
```

---

## Useful links

- [Click! Material (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)
- [Click! PotionEffectType (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/potion/PotionEffectType.html)
- [Click! MiniMessage format (official)](https://docs.papermc.io/adventure/minimessage/format)