config.yml defines the general plugin behavior.

## Full file example
```yml
purchase:
  # Global currency for title purchases
  # Possible values: PLAYERPOINTS or VAULT
  currency-provider: PLAYERPOINTS

placeholders:
  # What to show when there is no active title
  none-word: "none"

validation:
  # How often (in seconds) to check expired temporary titles
  expiry-check-interval-seconds: 30

menu:
  # How often (in ticks) to refresh open GUI menu
  # 20 ticks = 1 second
  auto-refresh-ticks: 20
```

## Explanation
- purchase.currency-provider  
  Selects which economy system is used for title purchases.
- placeholders.none-word  
  Fallback word for placeholder output when title is not active.
- validation.expiry-check-interval-seconds  
  Expiration check frequency for temporary titles.
- menu.auto-refresh-ticks  
  Menu refresh frequency so timers do not “freeze”.