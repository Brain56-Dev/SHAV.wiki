# shav

Сигнатурный антивирус для Linux: скан файловой системы, база сигнатур,
карантин, журналы и отчёты, открытые источники сигнатур, плагины, TUI и GUI.
Текущая версия — **4.3.0** (плагины API 2 и документация).

Репозиторий: <https://github.com/Brain56-Dev/SHAV> ·
Релизы: <https://github.com/Brain56-Dev/SHAV/releases>

## С чего начать

- [Установка и запуск](Getting-Started) — архив, сборка, первые команды, пути.
- [Архитектура](Architecture) — из чего состоит shav и как связаны части.
- [Плагины: API](Plugin-API) — как написать свой плагин.
- [Плагины: каталог](Plugin-Catalog) — 32 готовых плагина и их настройки.

## Для разработчика

- [Протокол ядер](Core-Protocol) — `THREAT`/`DONE` и коды выхода.
- [База сигнатур](Signature-Database) — текстовый формат, SQLite, миграция.
- [Сеть и источники](Network-and-Sources) — `net doctor|sources|fetch|build|update`.
- [Разработка и тесты](Development-and-Tests) — сборка, сьют, отладка, стиль.
- [Релизы](Release-Process) — версии, тег, CI, публикация.

## Что нового в 4.3.0

- **Плагины API 2**: метаданные в шапке, события `scan_start` и
  `on_quarantine`, хелперы, изоляция обработчиков в подоболочке.
- **`shav plugin`**: `list [--json]`, `info`, `on/off`, `doctor`, `path`.
- **30 новых плагинов**: журналы, уведомления, отчёты, политики, интеграции
  (Prometheus, Nagios, journald, syslog). Всего — 32.
- **Документация**: `docs/DEVELOPERS.md`, `docs/PLUGINS.md`, `plugins/README.md`
  и этот вики.

## Быстрые команды

```sh
shav scan ~/Downloads        # скан каталога
shav scan . --json           # машинный отчёт
shav plugin list             # каталог плагинов
shav plugin doctor           # диагностика плагинов
shav db info                 # база: формат, сигнатуры
shav net sources             # открытые источники
shav tui                     # консольный интерфейс
```

Исходники документации лежат в репозитории: `docs/`, `plugins/README.md`.
Содержимое вики повторяет их; при расхождении верьте репозиторию.
