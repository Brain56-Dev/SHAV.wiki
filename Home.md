# shav

Сигнатурный антивирус для Linux: скан файловой системы, база сигнатур,
карантин, журналы и отчёты, открытые источники сигнатур, плагины, TUI и GUI.
Текущая версия — **6.1** (GUI GTK4 + libadwaita).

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

## Что нового в 6.1

Полноценный GUI на **GTK4 + libadwaita** (переход с GTK3), по пункту 5
«Обители».

- **gui/ разбит по файлам**: `main.py` (Adw.Application, тёмная тема),
  `window.py` (Adw.NavigationSplitView + Stack), `backend.py`
  (**единственное** место связи: shavd-socket JSON + fallback CLI),
  `protocol.py`, `styles.py`, `widgets.py` (ColumnView-фабрика).
- **12 страниц**: dashboard, scan, threats, quarantine, database, log,
  **live** (камера наблюдения), **timeline** (лента времени),
  **passport** (паспорт файла), **anatomy** (анатомия находки),
  settings, about.
- Ни одна страница не вызывает subprocess напрямую — только backend.py.
- Старый GTK3 сохранён в `gui/legacy/` (fallback); `shav gui` выбирает GTK4.
- Зависимости: `python3-gi`, `gir1.2-gtk-4.0`, `gir1.2-adw-1`.

## Что нового в 6.0 (stable)

Стабилизация «Обители»: демон shavd проходит метрики приёмки.

- **p95 ответа демона < 50 мс** на локальном unix-socket (ping p95=0.7мс,
  history p95=1.9мс); секция 33.
- **Подъём serve-ядра < 10 с**: демон блокирующе прогревает py-ядро перед
  открытием сокета; первый клиентский scan быстрый, drill EICAR < 5 с
  (секции 34 и 30).
- **Сборка движка**: инкрементальная.
- **Тесты**: полный сьют 34 секции «ВСЕ ТЕСТЫ ПРОЙДЕНЫ».
- Версии: связка 6.0; ядра py 2.2.0, rs 0.5.1, cpp 0.5.1.
- Ограничения (serve-rs, GUI/TUI на протоколе) — 6.1.

## Что нового в 6.0-rc

Действия демона перестали быть заглушками.

- **`shav daemon rpc` action**: реальные операции:
  - `quarantine <path>` — поместить файл в карантин (`shav scan --quarantine`);
  - `trust <sha256>` — пометить доверенным в `file_history` (trust=trusted);
  - `undo <id|sha256>` — восстановить из карантина (`shav quarantine restore`)
    и/или сбросить доверие в `unknown`. Метрика: undo 20/20.
- **Пути**: демон вызывает CLI по абсолютному `SHAV_CLI=<корень>/shav`
  и serve-ядро по `bin/shav-core-py` — не зависит от PATH.
- **Тесты**: секции 31 (карантин 20 + undo 20/20) и 32 (trust/паритет py/rs);
  сьют 32 секции.
- Версии: связка 6.0-rc; ядра py 2.2.0, rs 0.5.1, cpp 0.5.1.

## Что нового в 6.0-beta

Второй этап «Обители»: демон держит **serve-ядро Python** — скан идёт без
перезапуска бинарника, повторный скан быстрее первого.

- **`serve` в shav-core-py (2.2.0)** — построчный JSON-RPC поверх
  `scan|check`: читает `{"cmd":"scan","path":...,"db":...,"opts":{...}}`
  со stdin, отвечает JSON-строкой (findings/stats); ядро не перезапускается
  между запросами; кэш вердиктов ускоряет повторные сканы.
- **shavd.scan через serve**: демон лениво поднимает py-ядро serve-процессом
  (warmup при старте), держит его живым; вердикты пишутся в историю
  (verdicts/file_history). `engine=rs` пока fallback на CLI-скан.
- **Метрики**: повторный скан ≥2× (через демон 4.3с→1.9с), drill EICAR < 5 с.
- **Тесты**: секции 29 (serve-ускорение) и 30 (drill+история).
- Версии: связка 6.0-beta; ядра py 2.2.0, rs 0.5.1, cpp 0.5.1.

## Что нового в 6.0-alpha

Первый этап дорожной карты **«Обитель»**: появляется демон `shavd` — единая
точка доступа клиентов к истории вердиктов и фоновым операциям.

- **daemon/shavd.py** — asyncio-демон на unix-socket
  (`$XDG_RUNTIME_DIR/shav.sock`), JSON-сообщения `\n`-терминатором:
  `ping`, `subscribe` (поток событий), `stats`, `events`, `history`,
  `record`, `scan`, `action`, `shutdown`. Только stdlib.
- **sqlite-история** `$SHAV_STATE/history.db` (WAL): `verdicts`, `events`,
  `file_history`; паспорт файла — первый/последний раз, изменения, доверие.
  Самовыход через `--idle` (по умолчанию 1800 с).
- **CLI**: `shav daemon start|status|stop|logs [N]|rpc <json>`,
  `shav history <sha256|md5>`, `shav doctor --deep`. Демон опционален:
  без него CLI/GUI/TUI работают как раньше (subprocess).
- В alpha `scan` и `action` — тонкие заглушки над существующим CLI
  (`shav scan --json`); serve-ядра и настоящий undo — этапы 6.0-beta/6.0-rc
  (план — `docs/roadmap-6.0.md` в репозитории).
- Тесты: секция 28 (демон поднимается, rpc ping/stats/history, stop).

## Что нового в 4.6.4-signatures

- **База сигнатур пополнена**: вместо демо-набора (7 записей) — 2589
  сигнатур: 1179 sha256, 1001 C2-домен/IP (regex), 409 вредоносных имён
  файлов; EICAR и демо сохранены.
- Источник: Neo23x0/signature-base (iocs/), открытые IOC.
- db/signatures.db проходит shav db verify без ошибок.

## Что нового в 4.6.3

- shav db verify перестал сыпать FutureWarning в stderr: regex теперь
  проверяются трансляцией POSIX ERE (как в ядре), а не напрямую.

## Что нового в 4.6.0

- **Логотип** — пиксельная морда волка в бейдже: ssets/shav-logo.svg;
  варианты в ssets/brand/ (графит, бейдж, ледяной). Ставится в меню и на
  рабочий стол, виден в шапке панели GUI и в TUI.
- **GUI 1.2:** сворачиваемая боковая панель — «иконки и названия» ↔
  «только иконки» (48 px), кнопка в шапке и Ctrl+B, режим в gui_sidebar.
- **TUI:** боковая панель с логотипом и списком экранов; F2 переключает
  режимы, 	ui_rail; на узком терминале по умолчанию только значки.

## Что нового в 4.5.1

- **Журнал запусков** `logs/ДДММГГГГ-runN.log`: шапка (версия, argv, cwd,
  pid, ядро), строки `start`, `cmd`, `scan`, `check`, `err`, `exit`;
  команда `shav logs path|list|tail|open|clean|line`; ключи `log_enabled`,
  `log_level`, `log_keep`, `log_dir`.
- **GUI (GTK3) 1.1:** исправлен `TypeError` в «Обзоре», кнопки
  «Обзор папки…»/«Обзор файла…», настройки по 7 вкладкам с поиском,
  `Ctrl+R` и `Ctrl+1…8`, страницы строятся по требованию.
- **TUI:** окно «Обзор» клавишей `O`, заработали модалки
  (`m_input`/`m_confirm`/`m_pager`/`m_pick`); 361 действие.
- **Установка:** `assets/shav.svg`, `shav.desktop` в меню и ярлык на рабочем
  столе (с `gio metadata::trusted`).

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
shav daemon start            # демон shavd + serve-ядро (фоном)
shav history <sha256>        # паспорт файла (через демон)
shav tui                     # консольный интерфейс
```

Исходники документации лежат в репозитории: `docs/`, `plugins/README.md`.
Содержимое вики повторяет их; при расхождении верьте репозиторию.
