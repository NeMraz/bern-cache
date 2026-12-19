# BERN Cache

Кеш клиента для автозагрузки лаунчером.

## Ссылки для лаунчера

- **Манифест версии (`version.json`):**
  `https://raw.githubusercontent.com/NeMraz/bern-cache/main/version.json`
- **Прямая ссылка на архив (`cache.zip`, v15):**
  `https://github.com/NeMraz/bern-cache/releases/download/v15/cache.zip`

## Как обновлять кеш

1. Пересобери `cache.zip` (содержимое папки `BERN` без лишней обёртки).
2. Создай новый релиз (например `v16`) и загрузи туда `cache.zip`.
3. Обнови `version`, `url`, `size` и `sha256` в `version.json`.
