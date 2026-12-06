# shav

Сигнатурный антивирус для Linux: скан файловой системы, база сигнатур,
карантин, журналы и отчёты, открытые источники сигнатур, плагины, TUI и GUI.
Текущая версия — **4.5.0** (плагины API 2 и документация).

Репозиторий: <https://github.com/Brain56-Dev/SHAV> ·
Релизы: <https://github.com/Brain56-Dev/SHAV/releases>

## С чего начать

- [Установка и запуск](Getting-Started) — архив, сборка, первые команды, пути.
- [Архитектура](Architecture) — из чего состоит shav и как связаны части.
- [Плагины: API](Plugin-API) — как написать свой плагин.
- [Плагины: каталог](Plugin-Catalog) — 62 готовых плагина и их настройки.

## Для разработчика

- [Протокол ядер](Core-Protocol) — `THREAT`/`DONE` и коды выхода.
- [База сигнатур](Signature-Database) — текстовый формат, SQLite, миграция.
- [Сеть и источники](Network-and-Sources) — `net doctor|sources|fetch|build|update`.
- [Разработка и тесты](Development-and-Tests) — сборка, сьют, отладка, стиль.
- [Релизы](Release-Process) — версии, тег, CI, публикация.

## Что нового в 4.5.0

- **`shav plugin new <id>`** — заготовка плагина в пользовательском каталоге
  (метаданные, `on_detect`, подписка); существующий файл не перезаписывается.
- **Фильтры каталога:** `list --tags log`, `--enabled`, `--disabled`,
  `--user`, `--system` — работают и с `--json`.
- **TUI:** экран «Плагины» читает оба каталога, показывает статус и источник,
  новое действие `t` — включить/выключить (360 действий).
- **Windows-бета:** `win/shav.py` и `win/shav.cmd`, сборка `tools/mkwin.sh`
  в локальный `dist-win/` (в релизы не попадает).

## Плагины и отчёты (4.3.1)

- 62 плагина: детект поверх ядра, отчёты SARIF/JUnit/JSON/HTML,
  интеграции Discord/Matrix/ntfy/Gotify/GitHub, мониторинг StatsD/InfluxDB/
  Zabbix/healthchecks, политики карантина и уведомлений.

## Плагины API 2 (4.3.0)

- Метаданные в шапке, события `scan_start` и `on_quarantine`, хелперы,
  изоляция обработчиков в подоболочке.
- Команда `shav plugin list|info|on|off|doctor|path`.
- Документация: `docs/DEVELOPERS.md`, `docs/PLUGINS.md`, `plugins/README.md`
  и этот вики.

## Быстрые команды

```sh
shav scan ~/Downloads        # скан каталога
shav scan . --json           # машинный отчёт
shav plugin list --tags log  # каталог плагинов (фильтр по тегу)
shav plugin new my_hook      # заготовка своего плагина
shav plugin doctor           # диагностика плагинов
shav db info                 # база: формат, сигнатуры
shav net sources             # открытые источники
shav tui                     # консольный интерфейс
```

Исходники документации лежат в репозитории: `docs/`, `plugins/README.md`.
Содержимое вики повторяет их; при расхождении верьте репозиторию.
