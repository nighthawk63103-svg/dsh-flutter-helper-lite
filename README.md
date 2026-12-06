# dsh-flutter-helper-lite — v1.9.0

[![Plugin Version](https://img.shields.io/badge/version-v1.9.0-blue)](package.json)

[🇷🇺 Русская версия ниже](#-русская-версия)

**Current version: `v1.9.0`** (see `package.json` → `"version": "1.9.0"`)

**Lightweight Flutter helper plugin for DeepSeek Harness — runs Flutter, Git and the project's helper scripts directly from Node.js. Works on Linux, macOS and Windows.**

Repository: https://github.com/nighthawk63103-svg/dsh-flutter-helper-lite

## Why This Plugin?

1. **No shell or PTY in the loop** — Flutter, Git and project scripts are spawned
   directly from Node.js, so a broken pseudo-terminal cannot hang the session.
   Project scripts are POSIX bash (`.sh`), which keeps the same plugin usable on
   Linux, macOS and Windows.
2. **Compact, model-agnostic context** — works with any OpenAI-compatible model;
   local models are optional. A lightweight code outline and trimmed script output
   keep tool results focused.
3. **Code Safety Checkpoints** — built-in Git snapshot and rollback tools protect
   your project from accidental syntax breaks during AI edits.
4. **Zero External Dependencies** — uses only built-in Node.js modules
   (`node:fs`, `node:path`, `node:child_process`), requiring no third-party packages.

## Available Tools

* **`flutter_outline`** — extracts a `.dart` file skeleton (`class`, `void`, `Widget`, `Future<`, `State<` with line numbers), skipping comments, for fast navigation without context overflow.
* **`flutter_check`** — formats the selected file (`dart format <file>`) and runs static analysis (`flutter analyze`) inside the detected Flutter project root.
* **`git_save`** — creates a Git checkpoint (`git add` + `git commit -m "checkpoint"`) before editing files.
* **`git_undo`** — reverts uncommitted changes (all tracked changes, or only the given path) if an edit breaks compilation.
* **`git_push`** — pushes the current branch to `origin` (reads `GITHUB_TOKEN` from a local `.env` file via a secure Git credential helper; without it, falls back to normal Git credentials).
* **`flutter_build_apk`** — builds a release Android APK (`flutter build apk --release`) and copies it to the requested path (requires Android SDK & JDK 17).
* **`run_script`** — executes one allowlisted project script with `bash` from the Flutter project root. Output is trimmed to the last 4,000 characters to save tokens. **In `v1.9.0` the allowlist contains 22 POSIX scripts**: ten in the project root (`check_and_test.sh`, `build_apk.sh`, `backup_git.sh`, `project_map.sh`, `symbols_map.sh`, `fast_check.sh`, `git_diff_summary.sh`, `context_pack.sh`, `autofix.sh`, `release_all.sh`) and twelve under `scripts/` (`state_snapshot`, `test_failures`, `scope_guard`, `api_outline`, `check_protected_files`, `check_sqlite_isolation`, `spec_tracker`, `gen_docs`, `gen_model_parts`, `gen_service_stub`, `gen_test_skeletons`, `bump_version`). Script names are accepted with or without the `.sh` suffix; any other name is rejected, so a model-supplied string can never become an arbitrary command.

Paths are resolved from the nearest parent directory containing `pubspec.yaml`
(Flutter tools / scripts) or `.git` (Git tools), so tools work regardless of the
host process working directory.

## Tools Reference (v1.9.0)

| Tool | Purpose | Args | Exit codes |
| --- | --- | --- | --- |
| `flutter_outline` | Class/void/Widget/State outline with line numbers | `filePath` (required) | `0` (text result) |
| `flutter_check` | `dart format <file>` + `flutter analyze` | `filePath` (required) | `0`; report says when a check failed |
| `git_save` | Stage + commit a checkpoint | `message?`, `paths?`, `filePath?` | `0`; error text on git failure |
| `git_undo` | Revert uncommitted changes | `filePath?` | `0`; error text on git failure |
| `git_push` | Push the current branch to `origin` | none | `0`; error text on failure |
| `flutter_build_apk` | Build a release APK and copy it | `outputPath` (required) | `0`; error text on failure |
| `run_script` | Run an allowlisted project script | `scriptName` (required, `.sh` optional), `compact?`, `dryRun?` | `0`; script failure reported in text |
| `check_gitignore` | Assert the required ignore patterns | `gitignorePath?` | `0` OK / `1` MISSING |
| `check_diff_paths` | Assert the diff avoids `docs/protected.json` paths | `configPath?`, `baseRef?` | `0` OK / `1` TOUCHED |
| `flutter_test_summary` | One-line test tally | none | `0` / `1` when any test failed |
| `version_bump` | Delegate to `scripts/bump_version.sh` | `arg` = major\|minor\|patch, `dryRun?` | script exit code echoed in output |
| `git_secret_scan` | Scan all history for secret filenames | `patterns?` (array) | `0` CLEAN / `1` HISTORY |

`dryRun` is forwarded only to `gen_docs` and `gen_model_parts`; other scripts never
receive the flag.

## Maintenance notes

* **Reloading after a code change** — `index.js` is evaluated when the plugin bundle is registered. After editing it, toggle the bundle off and on again: HMR does not pick up new or changed tool definitions.
* **Installed from GitHub** — the desktop profile depends on `github:nighthawk63103-svg/dsh-flutter-helper-lite`. To ship a change: commit, push, then run `pnpm update @local/flutter-helper` in `~/.dsh/profiles/desktop` and restart DSH.
* **`check_diff_paths` baseline** — `docs/protected.json` is the source of truth for protected paths and the diff-base configuration. The tool resolves its base as `baseRef` → `config.base` → the first existing entry of `config.baseFallback` → the repository's first commit.

## Helper Scripts (Optional)

The scripts below live in the project and are exposed through `run_script`. They are
POSIX bash: `#!/usr/bin/env bash`, `set -euo pipefail`, ASCII-only output, and ten
lines of stdout at most.

### Project root (10)

* **`check_and_test.sh`** — `dart format`, `flutter analyze`, `flutter test`.
* **`fast_check.sh`** — `dart format lib` + `flutter analyze --no-pub` (skips package resolution).
* **`autofix.sh`** — `dart fix --apply`, `dart format lib test`, `flutter analyze --no-pub`.
* **`build_apk.sh`** — checks the signing files, builds split-per-abi, copies version-tagged APKs and prints the signer DN plus SHA-256.
* **`release_all.sh`** — autofix → tests → release APK → copy to `build/mindmap_app.apk` → commit; stops at the first failure.
* **`backup_git.sh`** — stages everything, commits a timestamped backup and pushes.
* **`project_map.sh`** — `lib/*.dart` with line counts, copied to the clipboard when a tool is available.
* **`symbols_map.sh`** — class/method map of every `lib/*.dart` with line numbers.
* **`context_pack.sh`** — last three commits plus the symbol map in one cheap output.
* **`git_diff_summary.sh`** — short `git status -s` plus `git diff --stat`.

### `scripts/` (12)

* **`state_snapshot.sh`** — seven-line STATE block (branch, head, tag, dirty, baseline, next); `--gates` adds protected/sqlite results.
* **`test_failures.sh`** — runs the tests and prints at most five failure lines; refreshes `docs/specs/test_baseline.txt` on green.
* **`scope_guard.sh`** — fails when changed paths fall outside `docs/scope.json`.
* **`check_protected_files.sh`** — fails when protected files changed; supports `unlock`.
* **`check_sqlite_isolation.sh`** — asserts `package:sqflite` appears only in `lib/db_helper.dart`.
* **`api_outline.sh`** — compact public-API map of `lib/*.dart`, 60 lines max.
* **`spec_tracker.sh`** — writes the spec `.state.md` and keeps `[x]` marks.
* **`gen_docs.sh`** / **`gen_model_parts.sh`** — template and skeleton generators with `--force` and `--dry-run`.
* **`gen_service_stub.sh`** / **`gen_test_skeletons.sh`** — service stub and pending-test generators.
* **`bump_version.sh`** — bumps `major|minor|patch`, updates `CHANGELOG.md`, supports `--dry-run`.

Two more scripts exist but are intentionally not allowlisted: `make_icon.sh`
(regenerates launcher icons) and `restore-secrets.sh` (backs up secrets and
configs). Run them from a terminal.

## Installation

1. Make sure **Flutter SDK** and **Git** are installed and on your `PATH` (plus **Android SDK & JDK 17** if you plan to build APKs).
2. In **DeepSeek Harness**, open **Plugins → `+ Add Plugin`**.
3. Paste the repository URL: https://github.com/nighthawk63103-svg/dsh-flutter-helper-lite
   *(or pick **Local directory** in the source dropdown and point at a downloaded copy).*
4. Click **Install** and enable the plugin toggle.
5. *(Optional)* To use `git_push`, create a `.env` file in the plugin folder with `GITHUB_TOKEN=your_token` (`.env` is gitignored).

## License

MIT License

---

# 🇷🇺 Русская версия — v1.9.0

**Версия плагина: `v1.9.0`** (см. `package.json` → `"version": "1.9.0"`)

**Облегчённый плагин для разработки на Flutter в DeepSeek Harness — запускает Flutter, Git и вспомогательные скрипты проекта напрямую из Node.js. Работает на Linux, macOS и Windows.**

Репозиторий на GitHub: https://github.com/nighthawk63103-svg/dsh-flutter-helper-lite

## Зачем нужен этот плагин?

1. **Без шелла и PTY** — Flutter, Git и скрипты проекта запускаются напрямую из
   Node.js, поэтому сломанный псевдотерминал не может подвесить сессию. Скрипты
   проекта — POSIX bash (`.sh`), поэтому плагин одинаково работает на Linux,
   macOS и Windows.
2. **Компактный контекст без привязки к модели** — плагин работает с любой
   OpenAI-совместимой моделью; локальные модели опциональны. Оглавление кода и
   обрезка вывода скриптов сохраняют результаты инструментов сфокусированными.
3. **Защита от поломки кода** — встроенные точки отката Git позволяют быстро
   восстановить рабочую версию при неудачной правке.
4. **Ноль внешних зависимостей** — только встроенные модули Node.js
   (`node:fs`, `node:path`, `node:child_process`).

## Инструменты

* **`flutter_outline`** — извлекает «скелет» `.dart`-файла (`class`, `void`, `Widget`, `Future<`, `State<` с номерами строк), пропуская комментарии.
* **`flutter_check`** — форматирует выбранный файл (`dart format <file>`) и запускает `flutter analyze` в найденном корне проекта.
* **`git_save`** — создаёт контрольную точку (`git add` + `git commit -m "checkpoint"`).
* **`git_undo`** — откатывает незакоммиченные изменения (все или только указанный путь).
* **`git_push`** — отправляет текущую ветку в `origin` (читает `GITHUB_TOKEN` из `.env`, иначе обычные учётные данные Git).
* **`flutter_build_apk`** — собирает release-APK и копирует его по указанному пути (нужны Android SDK и JDK 17).
* **`run_script`** — запускает один разрешённый скрипт проекта через `bash` из корня проекта; вывод обрезается до последних 4000 символов. **В `v1.9.0` в белом списке 22 POSIX-скрипта**: десять в корне (`check_and_test.sh`, `build_apk.sh`, `backup_git.sh`, `project_map.sh`, `symbols_map.sh`, `fast_check.sh`, `git_diff_summary.sh`, `context_pack.sh`, `autofix.sh`, `release_all.sh`) и двенадцать в `scripts/` (`state_snapshot`, `test_failures`, `scope_guard`, `api_outline`, `check_protected_files`, `check_sqlite_isolation`, `spec_tracker`, `gen_docs`, `gen_model_parts`, `gen_service_stub`, `gen_test_skeletons`, `bump_version`). Имя принимается с суффиксом `.sh` и без него; любое другое отклоняется.

Пути определяются по ближайшей родительской папке с `pubspec.yaml` (инструменты
Flutter и скрипты) или `.git` (инструменты Git), поэтому плагин работает
независимо от рабочей директории хост-процесса.

## Примечания по обслуживанию

* **Перезагрузка после правки кода** — `index.js` читается при регистрации бандла. После правки выключите и снова включите бандл: HMR новые определения инструментов не подхватывает.
* **Установлен из GitHub** — профиль `desktop` зависит от `github:nighthawk63103-svg/dsh-flutter-helper-lite`. Чтобы доставить изменение: коммит, пуш, затем `pnpm update @local/flutter-helper` в `~/.dsh/profiles/desktop` и перезапуск DSH.
* **Базовая точка `check_diff_paths`** — источник истины это `docs/protected.json`; база выбирается как `baseRef` → `config.base` → первый существующий `config.baseFallback` → первый коммит репозитория.

## Вспомогательные скрипты (опционально)

Скрипты лежат в проекте и доступны через `run_script`. Это POSIX bash:
`#!/usr/bin/env bash`, `set -euo pipefail`, ASCII-only вывод, не более десяти
строк stdout.

### Корень проекта (10)

* **`check_and_test.sh`** — `dart format`, `flutter analyze`, `flutter test`.
* **`fast_check.sh`** — `dart format lib` + `flutter analyze --no-pub`.
* **`autofix.sh`** — `dart fix --apply`, `dart format lib test`, `flutter analyze --no-pub`.
* **`build_apk.sh`** — проверяет файлы подписи, собирает split-per-abi, копирует APK с версией в имени и печатает DN и SHA-256 подписанта.
* **`release_all.sh`** — autofix → тесты → release APK → копия в `build/mindmap_app.apk` → коммит; останавливается на первой ошибке.
* **`backup_git.sh`** — индексирует всё, делает коммит с датой и пушит.
* **`project_map.sh`** — `lib/*.dart` с числом строк, копирует в буфер обмена при наличии утилиты.
* **`symbols_map.sh`** — карта классов и методов по всем `lib/*.dart` с номерами строк.
* **`context_pack.sh`** — последние три коммита плюс карта символов одним дешёвым выводом.
* **`git_diff_summary.sh`** — короткий `git status -s` плюс `git diff --stat`.

### `scripts/` (12)

* **`state_snapshot.sh`** — семь строк STATE (ветка, head, тег, dirty, baseline, next); `--gates` добавляет результаты protected/sqlite.
* **`test_failures.sh`** — прогоняет тесты и печатает не более пяти строк падений; на зелёном обновляет `docs/specs/test_baseline.txt`.
* **`scope_guard.sh`** — падает, если изменённые пути вне `docs/scope.json`.
* **`check_protected_files.sh`** — падает при правке защищённых файлов; поддерживает `unlock`.
* **`check_sqlite_isolation.sh`** — проверяет, что `package:sqflite` есть только в `lib/db_helper.dart`.
* **`api_outline.sh`** — компактная карта публичного API `lib/*.dart`, максимум 60 строк.
* **`spec_tracker.sh`** — пишет `.state.md` спеки и сохраняет отметки `[x]`.
* **`gen_docs.sh`** / **`gen_model_parts.sh`** — генераторы шаблонов и скелетов с `--force` и `--dry-run`.
* **`gen_service_stub.sh`** / **`gen_test_skeletons.sh`** — генераторы заглушек сервисов и pending-тестов.
* **`bump_version.sh`** — поднимает `major|minor|patch`, обновляет `CHANGELOG.md`, поддерживает `--dry-run`.

Ещё два скрипта есть в проекте, но намеренно не в белом списке: `make_icon.sh`
(перегенерация иконок) и `restore-secrets.sh` (бэкап секретов и конфигов).
Запускать их из терминала.

## Установка

1. Убедитесь, что **Flutter SDK** и **Git** установлены и в `PATH` (плюс **Android SDK и JDK 17**, если собираете APK).
2. В **DeepSeek Harness** откройте **Плагины → `+ Добавить плагин`**.
3. Вставьте URL репозитория: https://github.com/nighthawk63103-svg/dsh-flutter-helper-lite
   *(либо выберите **Локальная папка** и укажите скачанную копию).*
4. Нажмите **«Установить»** и включите переключатель плагина.
5. *(Опционально)* Для `git_push` создайте в папке плагина `.env` со строкой `GITHUB_TOKEN=ваш_токен` (`.env` в `.gitignore`).

## Лицензия

MIT License
