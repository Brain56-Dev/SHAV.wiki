# Архитектура

## Что такое shav

Сигнатурный антивирус для Linux: обход файловой системы, поиск по sha256/md5,
байтовым и regex-сигнатурам, эвристики, карантин, журналы, отчёты, сеть для
обновления базы и работы с открытыми источниками. Интерфейсы — CLI, TUI
(curses) и GUI (GTK3). Всё написано на POSIX sh + Python 3 (stdlib) + Rust +
C++17; ни одна часть не требует демона.

Принципы, которые стоит сохранять при изменениях:

1. **Связка ничего не сканирует.** `shav` разбирает аргументы, вызывает ядро,
   собирает `THREAT`/`DONE`, применяет карантин, плагины и отчёты.
2. **Ядра не знают друг о друге.** Они общаются с связкой одним текстовым
   протоколом и ничего не пишут в stdout, кроме него.
3. **Всё работает без сети.** Сеть — отдельный слой (`net`, `update-check`),
   любая операция имеет офлайн-ветку.
4. **Формат базы — текст.** SQLite (`lib/dbstore.py`) — опция: C++-ядро и ядра
   Конструктора получают текстовую выгрузку `$DBFILE.txt`.
5. **Никаких зависимостей сверх stdlib**, кроме rustc/g++ для пересборки ядер
   и PyGObject для GUI.

## Структура репозитория

```
shav                     пускач и связка (POSIX sh)
shav-tui, shav-gui       короткие пускачи интерфейсов
lib/                     sh-библиотеки и python-модули:
  quarantine.sh          карантин: QMOV, manifest.db, restore, purge
  report.awk             вывод ядра → человек / JSON / jsonl / порог --fail-on
  ed25519.py             подпись и проверка базы (RFC 8032, stdlib)
  clamav2shav.py         импорт баз ClamAV
  dbsources.py           открытые источники: загрузка, парсеры, сборка
  dbstore.py             SQLite-хранилище сигнатур
core-py/shav-core-py     ядро Python (скан по умолчанию, сеть)
core-rs/src/main.rs      ядро Rust (быстрый скан)
core-cpp/core.cpp        ядро базы C++17
tui/shav_tui.py          TUI на curses (только stdlib)
gui/shav_gui.py          GTK3 GUI (PyGObject, работает через CLI)
tools/coreforge.py       Конструктор ядер (py/rs/cpp, модули)
tools/mkrelease.sh       каталог релиза (tar.gz, база, SHA256SUMS)
tools/release_notes.sh   текст GitHub-релиза с инструкцией по запуску
plugins/                 плагины API 2 (см. docs/PLUGINS.md)
db/ conf/ systemd/       база, конфиг, юниты и таймеры
tests/                   тест-сьют (19 секций + GUI-смоук)
docs/                    документация
.github/workflows/       CI: сборка, тесты, публикация релиза
```

## Точки входа

| Команда | Что происходит |
|---|---|
| `shav scan <путь>...` | `scan_core` → буфер `THREAT/DONE` → плагины → `report.awk` → журнал, уведомление, код |
| `shav check <файл>` | `scan_core check` для одного файла, без обхода каталога |
| `shav db ...` | C++-ядро (`info/add/verify/stats/delta/dedup`) или SQLite (`lib/dbstore.py`) по формату файла |
| `shav net ...` | Python-ядро: `doctor`, `sources`, `update`, `fetch`, `build` |
| `shav plugin ...` | связка: каталог, включение/выключение, доктор |
| `shav tui` / `shav gui` | `exec python3 tui/shav_tui.py` / `gui/shav_gui.py` |
| `shav selftest` | self-тесты всех трёх ядер |
| `shav doctor` | диагностика окружения |
| `shav stats [--json]` | сводка: база, карантин, журнал |

Диспетчер — цепочка `if [ "$cmd" = ... ]` в конце `shav`; новые команды
добавляются туда же и в `usage()`.

## Как читать дальше

- [Протокол ядер](Core-Protocol) — что именно ядро отдаёт связке.
- [База сигнатур](Signature-Database) — форматы базы.
- [Плагины](Plugin-API) — точки расширения.

Полный текст — `docs/DEVELOPERS.md` в репозитории.

---

[← Home](Home) · [Плагины](Plugin-API) · [Каталог](Plugin-Catalog) · [Разработка](Development-and-Tests) · [Релизы](Release-Process)
