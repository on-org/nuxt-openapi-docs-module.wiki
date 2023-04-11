
1. Add info - x-locales
2. 
```yaml
info:
  #  ...
  x-locales:
    en: English
    ru: Русский
```

2. Add locale text
```yaml
  /pet:
    post:
      # ...
      summary: Add a new pet to the store
      x-summary-ru: Добавить нового питомца в магазин
```

Example: ```example/docs/openapi/localization.yaml```