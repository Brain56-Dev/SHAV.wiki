# Установка и запуск

## Из архива релиза

Каждый релиз публикует `shav-<версия>.tar.gz`, базу сигнатур, `SHA256SUMS`
и `manifest.json`:

```sh
tar -xzf shav-4.5.1.tar.gz
cd SHAV
./shav version            # связка и версии каждого ядра (они разные)
./shav selftest           # самопроверка трёх ядер
./shav scan ~/Downloads   # первый скан
./shav tui                # консольный интерфейс
./shav gui                # GTK3, если есть python3-gi
```

Rust- и C++-ядра уже собраны; для пересборки — `./build.sh` (нужны `rustc`,
`g++`). Python-ядро работает всегда, если есть `python3` (3.8+).

## Установка в систему

```sh
./install.sh              # в ~/.local/bin, без root
./install.sh --system     # в /usr/local, нужен root
./install.sh --with-timer # плюс systemd-таймер еженедельного скана
shav doctor               # что доступно: ядра, GUI, таймеры
```

Arch: `makepkg -si` по `PKGBUILD` из репозитория.

## Пути

| Путь | Что там |
|---|---|
| `~/.config/shav/shav.conf` | настройки `key=value` |
| `~/.local/share/shav/db/signatures.db` | база сигнатур |
| `~/.local/state/shav/quarantine/` | карантин и `manifest.db` |
| `~/.local/state/shav/logs/` | журнал запусков `ДДММГГГГ-runN.log`; `scan.jsonl`, `plugins.log`, отчёты плагинов |
| `~/.local/state/shav/plugins/` | состояние плагинов (`index`, `disabled`) |

Переопределяются переменными `SHAV_CONF`, `SHAV_DB`, `SHAV_STATE`, каталог
комплекта — `SHAV_HOME`, каталог пользовательских плагинов — `SHAV_PLUGINS`.

## База сигнатур

```sh
shav net sources          # открытые источники и зеркала
shav net doctor           # проверить доступность адресов
shav net fetch            # скачать сырьё в $SHAV_STATE/dbsrc
shav net build            # собрать базу (дедуп, манифест, подпись)
shav db migrate           # перевести базу в SQLite
shav db verify            # проверить целостность
```

## Настройки, которые чаще всего меняют

```sh
shav conf set scan_max_file_mb=500
shav conf set scan_heuristics=entropy,elf,zip,tar,pe
shav conf set engine_default=rs       # быстрый Rust-скан
shav conf set notify_cmd="notify-send shav \"$SHAV_NOTIFY_MSG\""
```

## Журнал запусков

Каждый запуск `shav` (CLI, `gui`, `tui`, пункт меню) пишет свой файл
`logs/ДДММГГГГ-runN.log` — дата и номер запуска за день. Внутри шапка
(версия, argv, cwd, pid, ядро, пользователь) и строки `start`, `cmd`,
`scan`/`check`, `err`, `exit`.

```sh
shav logs path            # где журналы
shav logs list [N]        # последние N файлов
shav logs tail [N] [файл] # хвост журнала
shav logs open            # открыть каталог
shav logs clean [N]       # оставить N последних
```

Каталог: `log_dir` из conf → `SHAV_LOGDIR` → `logs/` рядом с комплектом →
`~/.local/state/shav/logs`. Ключи: `log_enabled=1`, `log_level=info`,
`log_keep=50` (сколько файлов хранить), `log_dir=`.

## Боковая панель

GUI: панель сворачивается кнопкой в её шапке или Ctrl+B — «иконки и
названия» ↔ «только иконки»; режим хранится в gui_sidebar.

TUI: F2 переключает то же самое; 	ui_rail=full|compact, пусто — ull на
терминале от 100 колонок, иначе compact.

## Коды выхода

| Код | Значение |
|---|---|
| 0 | находок нет |
| 1 | есть находки |
| 2 | ошибка (нет ядра, нет базы, неверные аргументы) |
| 3 | сработал `--fail-on <severity>` |

## Windows (бета)

Портативная сборка для Windows не публикуется в релизах: она собирается
локально и лежит в `dist-win/` (каталог в `.gitignore`).

```sh
sh tools/mkwin.sh          # в Linux/WSL → dist-win/shav-<версия>-win64.zip
```

Внутри — Python embeddable, `shav.cmd`, `shav.py`, ядро `core-py`, база, конфиг
и каталог плагинов. Работают `scan`, `check`, `db`, `plugin`, `stats`,
`doctor`, `net`, `selftest`. Не работают sh-хуки плагинов, TUI и GUI,
ядра C++/Rust. Подробности — `win/README-WINDOWS.md` в репозитории.

## Что дальше

- [Плагины](Plugin-API) — расширить поведение без правки ядра.
- [Архитектура](Architecture) — понять, где что лежит.
- [Разработка](Development-and-Tests) — собрать из исходников и прогнать тесты.
