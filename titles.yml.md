`tities.yml` — основной файл с титулами.

## Значения параметров `titles.yml`

- `titles` — корневой раздел, где хранятся все титулы.
- `<id титула>` (например `warrior`, `alchemist`) — внутренний ID титула для команд и placeholder-проверок.
- `display-name` — главное красивое имя титула (используется в меню и сообщениях плагина).
- `raw` — второе имя титула для внутреннего отображения в меню/чате внутри логики плагина (когда нужен отдельный стиль подписи).
- `visible` — формат отображения титула через placeholder-вывод (TAB, Scoreboard, Nametag, Hologram и т.д.).
- `description` — описание титула в карточке меню.
- `icon` — базовая иконка титула (Material), если состояние не переопределено в `menu-icons`.
- `menu-icons` — блок иконок титула по состояниям в меню.
- `menu-icons.not-owned` — иконка, когда титул не куплен.
- `menu-icons.not-owned.material` — материал предмета для состояния “не куплен”.
- `menu-icons.not-owned.glow` — включить/выключить перелив для состояния “не куплен”.
- `menu-icons.owned-inactive` — иконка, когда титул куплен, но не активирован.
- `menu-icons.owned-inactive.material` — материал предмета для состояния “куплен, но не активен”.
- `menu-icons.owned-inactive.glow` — перелив для состояния “куплен, но не активен”.
- `menu-icons.owned-active` — иконка, когда титул куплен и активен.
- `menu-icons.owned-active.material` — материал предмета для состояния “активен”.
- `menu-icons.owned-active.glow` — перелив для состояния “активен”.
- `enabled` — включен ли титул в системе (`true/false`).
- `purchase-options` — блок вариантов покупки титула.
- `purchase-options.permanent` — настройки покупки навсегда.
- `purchase-options.permanent.enabled` — доступна ли постоянная покупка (`true/false`).
- `purchase-options.permanent.cost` — цена покупки навсегда.
- `purchase-options.temporary` — варианты временной покупки (ключ = длительность, значение = цена).
- `purchase-options.temporary.<duration>` — конкретная длительность (`1h`, `7d`, `30d` и т.д.) с ценой.
- `effects` — список эффектов, которые применяются, пока титул активен.
- `effects[].type` — тип эффекта (`max_health`, `potion`, `permission`, `command`, `mining_3x3` или `template`).
- `effects[].amount` — значение для эффекта `max_health`.
- `effects[].effect` — тип зелья для эффекта `potion`.
- `effects[].amplifier` — уровень эффекта зелья (0 = I, 1 = II, 2 = III).
- `effects[].ambient` — атмосферный режим эффекта зелья (`true/false`).
- `effects[].particles` — показывать частицы эффекта (`true/false`).
- `effects[].icon` — показывать иконку эффекта (`true/false`).
- `effects[].nodes` — список permission-нод для эффекта `permission`.
- `effects[].on-activate` — команды при активации титула для эффекта `command`.
- `effects[].on-deactivate` — команды при деактивации титула для эффекта `command`.
- `effects[].tools` — разрешенные инструменты для эффекта `mining_3x3`.
- `effects[].worlds` — разрешенные миры для эффекта `mining_3x3`.
- `effects[].disabled-blocks` — блоки, которые нельзя ломать эффектом `mining_3x3`.
- `effects[].template` — подключение шаблона эффекта из `effects.yml`.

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