`menus.yml` управляет GUI меню титулов: слоты, навигация, карточки, тексты.

## Пример полного файла
```yml
menu:
  title: "<gradient:#00C6FF:#0072FF><bold>ТИТУЛЫ</bold></gradient>"
  size: 54

  filler:
    material: "BLACK_STAINED_GLASS_PANE"
    name: " "
    slots: [0,1,2,3,5,6,7,8,45,46,47,48,50,51,52,53]

  info:
    slot: 4
    no-active: "<#ff4d4f>Отсутствует</#ff4d4f>"
    balance-fallback: "0"
    name: "<gradient:#1dd1a1:#10ac84><bold>Информация</bold></gradient>"
    lore:
      - "<#dfe6e9>Ваш баланс: <#00d2d3>{balance}</#00d2d3></#dfe6e9>"
      - "<#dfe6e9>Ваши титулы: <#74b9ff>{owned_total}</#74b9ff></#dfe6e9>"
      - "<#dfe6e9>Активный: {active}</#dfe6e9>"
      - "<#dfe6e9>Срок активного: <#55efc4>{active_expiry}</#55efc4></#dfe6e9>"

  title-slots: [10,11,12,13,14,15,16,19,20,21,22,23,24,25,28,29,30,31,32,33,34]

  navigation:
    prev-slot: 45
    next-slot: 53
    page-slot: 49
    prev-name: "<#81ecec>Предыдущая страница</#81ecec>"
    next-name: "<#81ecec>Следующая страница</#81ecec>"
    page-name: "<gradient:#a29bfe:#6c5ce7>Страница {page}/{pages}</gradient>"

  cards:
    separator: "<#3a3a3a>──────────────</#3a3a3a>"

    name:
      not-owned: "<#ff7675><bold>✖ {name}</bold></#ff7675>"
      owned-inactive: "<#74b9ff><bold>• {name}</bold></#74b9ff>"
      owned-active: "<#55efc4><bold>✔ {name}</bold></#55efc4>"

    not-owned:
      - "{line}"
      - "<#b2bec3>{description}</#b2bec3>"
      - "<#55efc4>Цена: <#00cec9>{cost}</#00cec9></#55efc4>"
      - "<#a29bfe>Срок: {purchase_options}</#a29bfe>"
      - " "
      - "<#74b9ff>Нажмите, чтобы купить</#74b9ff>"
      - "{line}"

    owned-inactive:
      - "{line}"
      - "<#b2bec3>{description}</#b2bec3>"
      - "<#ffeaa7>Срок: <#55efc4>{owned_expiry}</#55efc4></#ffeaa7>"
      - "<#fdcb6e>Статус: <#ff7675>не активирован</#ff7675></#fdcb6e>"
      - " "
      - "<#55efc4>Нажмите, чтобы активировать</#55efc4>"
      - "{line}"

    owned-active:
      - "{line}"
      - "<#b2bec3>{description}</#b2bec3>"
      - "<#ffeaa7>Срок: <#55efc4>{owned_expiry}</#55efc4></#ffeaa7>"
      - "<#55efc4>Статус: <#00b894>активирован</#00b894></#55efc4>"
      - " "
      - "<#ff7675>Нажмите, чтобы деактивировать</#ff7675>"
      - "{line}"
```

## Переменные menus.yml
- `{balance}` — баланс игрока (из выбранной экономики: Vault/PlayerPoints).
- `{owned_total}` — количество купленных титулов игрока в формате `куплено/всего` (пример: `2/5`).
- `{active}` — активный титул игрока (или текст отсутствия, если титул не выбран).
- `{active_expiry}` — срок активного титула (`навсегда` или оставшееся время).
- `{name}` — имя текущего титула для карточки (обычно `display-name`).
- `{title_id}` — внутренний ID титула (например `warrior`, `miner`).
- `{description}` — описание титула из `titles.yml`.
- `{cost}` — цена покупки текущего титула.
- `{purchase_options}` — варианты покупки (например `навсегда`, `30d`, `7d` и т.д.).
- `{owned_expiry}`— срок владения этим титулом у игрока (`навсегда` или остаток времени).
- `{line}` — разделитель из `menu.cards.separator` (декоративная линия для лора).

## Материалы
- [Нажми! Material (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)