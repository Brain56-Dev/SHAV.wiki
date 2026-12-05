# База сигнатур


### 5.1. Текстовый формат

```
# комментарий
H|sha256-hex64|Имя|severity
M|md5-hex32|Имя|severity
B|hex-образец с ??|Имя|severity
R|регулярное выражение|Имя|severity
F|подстрока имени|Имя|severity
```

`severity` ∈ `low|medium|high|critical`. Поле `value` может содержать `|`
(regex) — все парсеры обязаны разбирать строку справа, отрезая `severity`,
`name`, `type`.

### 5.2. SQLite

`lib/dbstore.py` — стандартная библиотека `sqlite3`, режим WAL:

```sql
meta(key TEXT PRIMARY KEY, value TEXT);
sigs(kind TEXT, value TEXT, name TEXT, severity TEXT,
     source TEXT, added TEXT, UNIQUE(kind, value));
```

Команды: `migrate`, `export-text`, `text-view`, `build`, `info`, `stats`,
`verify`, `dedup`, `add`, `delta`, `apply`, `vacuum`, `count`.
Связка выбирает реализацию по первым 16 байтам файла (`SQLite format 3`).

При миграции старая база остаётся `.bak`, текстовая выгрузка — `.txt`;
C++-ядро и ядра Конструктора получают `.txt` через `db_text_view`.

## Полезные команды

```sh
shav db info                 # формат, количество, типы
shav db stats                # расширенная статистика
shav db verify               # проверка целостности
shav db add-hash <файл> Имя high
shav db add-sig 'regex' Имя medium
shav db dedup                # убрать повторы
shav db migrate              # текст → SQLite (старый файл .bak)
shav db export-text          # SQLite → текст для C++-ядра
shav db delta a.db b.db      # что изменилось между базами
```

## Импорт и источники

```sh
shav import-clamav main.hdb daily.ndb --severity high
shav net fetch && shav net build
```

---

[← Home](Home) · [Плагины](Plugin-API) · [Каталог](Plugin-Catalog) · [Разработка](Development-and-Tests) · [Релизы](Release-Process)
