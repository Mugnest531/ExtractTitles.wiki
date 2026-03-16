# menus.yml

## Базовые параметры
- `menu.title` — заголовок GUI
- `menu.size` — размер инвентаря (кратно 9)
- `menu.filler.*` — заполнитель
- `menu.info.*` — карточка информации игрока
- `menu.title-slots` — слоты карточек титулов
- `menu.navigation.*` — пагинация

## Карточки титулов
- `menu.cards.separator` — разделительная линия
- `menu.cards.name.not-owned` — имя карточки, если титул не куплен
- `menu.cards.name.owned-inactive` — имя карточки, если куплен, но не активен
- `menu.cards.name.owned-active` — имя карточки, если активен
- `menu.cards.not-owned` — lore для некупленного
- `menu.cards.owned-inactive` — lore для купленного
- `menu.cards.owned-active` — lore для активного

## Переменные для карточек
- `{name}`
- `{title_id}`
- `{description}`
- `{cost}`
- `{purchase_options}`
- `{owned_expiry}`
- `{line}`

## Материалы (иконки)
Используйте enum `Material`, например: `BARRIER`, `DIAMOND_PICKAXE`, `PAPER`.

Официальный список:
- https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html
