# Протокол ядер


Ядро скана печатает строки с табуляцией, по одной на событие:

```
DB     <путь к базе> <сигнатур>
PROG   <файл>                 прогресс (только при --progress)
THREAT <файл> <имя> <опасность> <тип> <детали>
SKIP   <файл> <причина>
ERR    <сообщение>
DONE   scanned=N skipped=N threats=N seconds=S core=py|rs
```

- `THREAT` — шесть полей; `тип` ∈ `hash|content|heuristic|plugin`.
- `DONE` — всегда последняя строка; по ней связка считает итоги.
- Коды выхода: `0` — чисто, `1` — находки, `2` — ошибка, `3` — сработал
  `--fail-on` (ставит связка, не ядро).
- Любая строка, кроме перечисленных, считается мусором и игнорируется
  отчётом; плагины не должны писать в stdout.

Ядро базы (`shav-db`) отвечает на `verify|stats|delta|dedup|selftest`
текстовыми отчётами; формат `verify` — строки `E|…`/`total=…`, его разбирает
`sh_db_verify`.

## Проверка руками

```sh
bin/shav-core-py scan --db ~/.local/share/shav/db/signatures.db ~/Downloads
bin/shav-scan scan --db ~/.local/share/shav/db/signatures.db ~/Downloads
```

Оба ядра должны дать одинаковый набор `THREAT` (порядок строк может отличаться).

---

[← Home](Home) · [Плагины](Plugin-API) · [Каталог](Plugin-Catalog) · [Разработка](Development-and-Tests) · [Релизы](Release-Process)
