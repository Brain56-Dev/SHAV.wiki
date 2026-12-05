# Релизы

## Релиз

1. Поднять версию: `shav`, три ядра, TUI, GUI, `PKGBUILD`, `CHANGELOG.md`,
   `README.md`, `docs/STRUCTURE.md`.
2. Записать раздел в `CHANGELOG.md` (`## 4.3.0 — …`).
3. Коммит, PR, merge в `main`.
4. Тег `v4.3.0` и push тега — GitHub Actions соберёт ядра, прогонит сьют,
   соберёт `dist/`, сгенерирует текст релиза (`tools/release_notes.sh`) и
   опубликует Release с архивом `shav-4.3.0.tar.gz`, базой и `SHA256SUMS`.
5. Обновить wiki (`docs/` → wiki-страницы) и граф Obsidian.

## Что публикуется

- `shav-<версия>.tar.gz` — всё в одном архиве (каталог `SHAV/`);
- `signatures.db` и `signatures.db.sha256`;
- `manifest.json` для `shav update-check`;
- `SHA256SUMS`;
- текст релиза: инструкция по запуску, установке, базе и раздел «Что нового»
  из `CHANGELOG.md` (генерируется `tools/release_notes.sh`).

Workflow: `.github/workflows/release.yml` — на push тега `v*` собирает ядра,
гоняет `tests/test_all.sh`, делает `dist/` и публикует Release.

---

[← Home](Home) · [Плагины](Plugin-API) · [Каталог](Plugin-Catalog) · [Разработка](Development-and-Tests) · [Релизы](Release-Process)
