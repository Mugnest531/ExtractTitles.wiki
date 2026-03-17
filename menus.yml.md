menus.yml controls the titles GUI menu: slots, navigation, cards, texts.

## Full file example
```yml
menu:
  title: "<gradient:#00C6FF:#0072FF><bold>TITLES</bold></gradient>"
  size: 54

  filler:
    material: "BLACK_STAINED_GLASS_PANE"
    name: " "
    slots: [0,1,2,3,5,6,7,8,45,46,47,48,50,51,52,53]

  info:
    slot: 4
    no-active: "<#ff4d4f>Absent</#ff4d4f>"
    balance-fallback: "0"
    name: "<gradient:#1dd1a1:#10ac84><bold>Information</bold></gradient>"
    lore:
      - "<#dfe6e9>Your balance: <#00d2d3>{balance}</#00d2d3></#dfe6e9>"
      - "<#dfe6e9>Your titles: <#74b9ff>{owned_total}</#74b9ff></#dfe6e9>"
      - "<#dfe6e9>Active: {active}</#dfe6e9>"
      - "<#dfe6e9>Active duration: <#55efc4>{active_expiry}</#55efc4></#dfe6e9>"

  title-slots: [10,11,12,13,14,15,16,19,20,21,22,23,24,25,28,29,30,31,32,33,34]

  navigation:
    prev-slot: 45
    next-slot: 53
    page-slot: 49
    prev-name: "<#81ecec>Previous page</#81ecec>"
    next-name: "<#81ecec>Next page</#81ecec>"
    page-name: "<gradient:#a29bfe:#6c5ce7>Page {page}/{pages}</gradient>"

  cards:
    separator: "<#3a3a3a>──────────────</#3a3a3a>"

    name:
      not-owned: "<#ff7675><bold>✖ {name}</bold></#ff7675>"
      owned-inactive: "<#74b9ff><bold>• {name}</bold></#74b9ff>"
      owned-active: "<#55efc4><bold>✔ {name}</bold></#55efc4>"

    not-owned:
      - "{line}"
      - "<#b2bec3>{description}</#b2bec3>"
      - "<#55efc4>Price: <#00cec9>{cost}</#00cec9></#55efc4>"
      - "<#a29bfe>Duration: {purchase_options}</#a29bfe>"
      - " "
      - "<#74b9ff>Click to buy</#74b9ff>"
      - "{line}"

    owned-inactive:
      - "{line}"
      - "<#b2bec3>{description}</#b2bec3>"
      - "<#ffeaa7>Duration: <#55efc4>{owned_expiry}</#55efc4></#ffeaa7>"
      - "<#fdcb6e>Status: <#ff7675>not activated</#ff7675></#fdcb6e>"
      - " "
      - "<#55efc4>Click to activate</#55efc4>"
      - "{line}"

    owned-active:
      - "{line}"
      - "<#b2bec3>{description}</#b2bec3>"
      - "<#ffeaa7>Duration: <#55efc4>{owned_expiry}</#55efc4></#ffeaa7>"
      - "<#55efc4>Status: <#00b894>activated</#00b894></#55efc4>"
      - " "
      - "<#ff7675>Click to deactivate</#ff7675>"
      - "{line}"
```

## Variables in menus.yml
- {balance} — player balance (from selected economy: Vault/PlayerPoints).
- {owned_total} — number of owned titles in owned/total format (example: 2/5).
- {active} — player’s active title (or absence text if no title selected).
- {active_expiry} — active title duration (forever or remaining time).
- {name} — current title name for card (usually display-name).
- {title_id} — internal title ID (for example warrior, miner).
- {description} — title description from titles.yml.
- {cost} — purchase price of current title.
- {purchase_options} — purchase options (for example forever, 30d, 7d, etc.).
- {owned_expiry}— ownership duration of this title for player (forever or remaining time).
- {line} — separator from menu.cards.separator (decorative lore line).

## Materials
- [Click! Material (Paper)](https://jd.papermc.io/paper/1.21.1/org/bukkit/Material.html)
