`tities.yml` — основной файл, где создаются и настраиваются все титулы.

## Полная структура одного титула

```yml
titles:
  <id_титула>:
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

## Что означает каждый параметр

### `titles`
Корневой раздел всех титулов.

### `<id_титула>`
Внутренний ID титула. Используется в:
- командах (`/extracttitles buy <id>`)
- placeholder проверках (`%extracttitles_has_title_<id>%`)

Примеры ID: `warrior`, `miner`, `alchemist`.

---

### `display-name`
Главное красивое имя титула.
Используется в меню и сообщениях плагина.

### `raw`
Второе имя титула для внутреннего отображения в меню/чате внутри логики плагина, когда нужен отдельный стиль подписи.

### `visible`
Формат титула для placeholder-вывода во внешние плагины:
- TAB
- Scoreboard
- Nametag
- Hologram

---

### `description`
Описание титула, показывается в карточке меню (`{description}`).

### `icon`
Базовый материал-иконка титула.

Список материалов:
- [Нажми! Material (официально)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)

---

### `menu-icons`
Иконки титула в меню по состояниям.

#### `menu-icons.not-owned`
Состояние, когда титул не куплен.
- `material` — предмет для отображения
- `glow` — включить перелив (`true/false`)

#### `menu-icons.owned-inactive`
Состояние, когда титул куплен, но не активирован.
- `material`
- `glow`

#### `menu-icons.owned-active`
Состояние, когда титул куплен и активен.
- `material`
- `glow`

---

### `enabled`
Включен ли титул в системе:
- `true` — титул доступен
- `false` — титул отключен

---

### `purchase-options`
Блок вариантов покупки.

#### `purchase-options.permanent`
Покупка навсегда.
- `enabled` — включить/выключить постоянную покупку
- `cost` — цена постоянной покупки

#### `purchase-options.temporary`
Покупка на время.
Формат:
- слева пишешь время покупки (`1h`, `7d`, `30d`)
- справа пишешь цену за этот срок

Пример:
```yml
temporary:
  6h: 80
  3d: 200
  14d: 650
```

Поддерживаемые единицы длительности:
- `h` — часы
- `d` — дни

Примеры:
- `1h`
- `12h`
- `2d`
- `7d`
- `30d`
- `90d`

---

### `effects`
Список эффектов, которые работают, пока титул активен.

Можно указать:
- встроенные эффекты (`type: max_health`, `potion`, `permission`, `command`, `mining_3x3`)
- или шаблон из `effects.yml`:
```yml
effects:
  - template: speed_boost
```

---

## Полный понятный пример (2 титула)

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

---

## Как создать свой титул за 1 минуту

1. Скопируй блок любого титула из примера.
2. Переименуй ID (`warrior` -> `fisher`).
3. Измени `display-name`, `raw`, `visible`, `description`.
4. Поставь `icon` и `menu-icons` материалы.
5. Выбери покупку:
   - навсегда (`permanent.enabled: true`)
   - или на время (`temporary: 7d: 300`)
6. Добавь `effects`.
7. Выполни `/extracttitles reload`.

Пример минимального своего титула:
```yml
titles:
  fisher:
    display-name: "<gradient:#4facfe:#00f2fe><bold>Рыбак</bold></gradient>"
    raw: "<#4facfe>[Рыбак]</#4facfe>"
    visible: "<#00f2fe>Рыбак</#00f2fe>"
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
```

---

## Полезные ссылки

- [Нажми! Material (официально)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)
- [Нажми! PotionEffectType (официально)](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionEffectType.html)
- [Нажми! MiniMessage формат (официально)](https://docs.papermc.io/adventure/minimessage/format)