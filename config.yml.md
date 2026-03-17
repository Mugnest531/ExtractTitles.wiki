`config.yml` controls global plugin behavior.

## Full file example
```yml
purchase:
  # Global currency provider for title purchases
  # Allowed values: PLAYERPOINTS or VAULT
  currency-provider: PLAYERPOINTS

placeholders:
  # Text shown when player has no active title
  none-word: "none"

validation:
  # How often (seconds) to check expired temporary titles
  expiry-check-interval-seconds: 30

menu:
  # How often (ticks) to refresh open GUI menu
  # 20 ticks = 1 second
  auto-refresh-ticks: 20
```

## Explanation
- `purchase.currency-provider`  
  Selects economy provider for title purchases.
- `placeholders.none-word`  
  Placeholder fallback text when no title is active.
- `validation.expiry-check-interval-seconds`  
  Expiration validation frequency.
- `menu.auto-refresh-ticks`  
  GUI refresh frequency for real-time timer updates.