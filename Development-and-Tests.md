# Разработка и тесты

## Сборка

```sh
bash build.sh                 # bin/shav-db (C++), bin/shav-scan (Rust), bin/shav-core-py
./install.sh                  # в ~/.local/bin
./install.sh --system         # в /usr/local (root)
./install.sh --with-timer     # плюс systemd-таймер еженедельного скана
```

Python-ядро — единственное обязательное: без него нет ни скана по умолчанию,
ни сети. Rust и C++ нужны для быстрого скана и работы с базой; при отсутствии
бинарника связка деградирует с понятным сообщением.

Портативная сборка для Windows (бета) — `sh tools/mkwin.sh`: складывает в
`dist-win/shav-<версия>-win64.zip` Python embeddable, `win/shav.py`,
`win/shav.cmd`, ядро и библиотеки. Каталог `dist-win/` в `.gitignore`, в
релизы Windows-пакет не попадает; sh-хуки плагинов там не исполняются.

## Тесты

```sh
bash tests/test_all.sh
```

24 секции: ed25519, импорт ClamAV, ядро базы (дельты, dedup), selftest ядер,
связка (скан `--json`, карантин), Python-ядро и эвристики, выбор ядра, TUI
smoke, GUI-смоук (если есть GTK), регрессии первого запуска и путей с `|`,
открытые источники и потоки, SQLite, статус-бар TUI, плагины, расширенные
плагины, `plugin new` и фильтры каталога, журналы запусков
(`logs/ДДММГГГГ-runN.log`).

Правила для новых тестов:

- временные каталоги в `$TMPDIR`, никаких записей в `$HOME`;
- проверять поведение, а не реализацию: код выхода, строки протокола, файлы;
- новая функциональность → новая секция с комментарием версии.

## Стиль кода

- `shav` и `lib/*.sh` — POSIX sh: без `[[ ]]`, массивов и `local`; проверка
  `shellcheck` приветствуется; все внешние вызовы — с `--` и `2>/dev/null`.
- Python — stdlib, без сторонних пакетов; функции короткие, ошибки — через
  `die()`/исключения с понятным текстом.
- Сообщения пользователю — по-русски, ключи конфига и протокол — латиницей.
- Никаких секретов в коде и логах.

## Отладка

```sh
sh -x ./shav scan ~/Downloads      # трассировка связки
SHAV_ENGINE=py ./shav scan . --json
SHAV_NO_PLUGINS=1 ./shav scan .    # исключить плагины
SHAV_PLUGIN_TIMING=1 ./shav scan . # время хуков → logs/hook_times.log
SHAV_PLUGIN_DEBUG=1 ./shav scan .  # события плагинов → logs/event_trace.log
./shav doctor                      # что доступно в окружении
./shav db info && ./shav db verify # состояние базы
./shav logs tail 60                # журнал последнего запуска
```

Журнал запусков (`logs/ДДММГГГГ-runN.log`) пишется всегда, когда включён
`log_enabled`, — это первое место, где видно, на каком шаге всё пошло не так.

Если ядро ведёт себя странно, сравните с Python-ядром:
`SHAV_ENGINE=rs ./shav scan . --json` против `SHAV_ENGINE=py`. Расхождение —
баг в ядре или в парсере связки; в обоих случаях нужен тест.

## Полезные переменные

| Переменная | Смысл |
|---|---|
| `SHAV_ENGINE=py\|rs\|custom:…` | выбрать ядро скана |
| `SHAV_NO_PLUGINS=1` | не загружать плагины |
| `SHAV_PLUGIN_TIMING=1` | время хуков в `logs/hook_times.log` |
| `SHAV_PLUGIN_DEBUG=1` | трассировка событий (`event_trace`) |
| `SHAV_CONF`, `SHAV_DB`, `SHAV_STATE` | пути конфига, базы, состояния |
| `SHAV_HOME` | каталог комплекта |
| `SHAV_PLUGINS` | каталог пользовательских плагинов |


---

[← Home](Home) · [Плагины](Plugin-API) · [Каталог](Plugin-Catalog) · [Разработка](Development-and-Tests) · [Релизы](Release-Process)
