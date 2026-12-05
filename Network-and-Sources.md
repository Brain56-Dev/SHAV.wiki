# Сеть и источники


- `lib/dbsources.py` — восемь источников: ClamAV `main/daily/bytecode`
  (`.cvd/.cld/.hdb/.hsb/.ndb/.mdb`), MalwareBazaar, ThreatFox, URLhaus,
  Feodo, OpenPhish. Зеркала, повторы, докачка `Range`, gzip, ETag-кэш,
  офлайн-режим, лимиты на источник и всего, манифест, подпись Ed25519.
- `net doctor` проверяет HEAD-запросами адреса зеркал.
- `net fetch` качает сырьё в `$SHAV_STATE/dbsrc`, `net build` собирает базу
  с дедупликацией и манифестом.
- Обновление готовой базы (`net update`) делает Python-ядро: основной URL,
  зеркала, sha256, `.sig` (если задан `db_update_pubkey`), режим `--delta`.

## Диагностика

```sh
shav net sources --json
shav net doctor --json
shav net fetch --src ~/.cache/shav-dbs
shav net build --src ~/.cache/shav-dbs --manifest build.json
shav update-check --json
```

Если сеть недоступна: `shav net build` работает по заранее скачанному
каталогу, `--offline` отключает любые запросы.

---

[← Home](Home) · [Плагины](Plugin-API) · [Каталог](Plugin-Catalog) · [Разработка](Development-and-Tests) · [Релизы](Release-Process)
