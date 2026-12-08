# FurrGram

Неофициальный клиент Telegram для Android с фурри-оформлением.

Основа — [exteraGram](https://github.com/exteraSquad/exteraGram) (GPL-3.0), который,
в свою очередь, построен на официальных исходниках
[Telegram for Android](https://github.com/DrKLO/Telegram).

> **Based on exteraGram** — https://github.com/exteraSquad/exteraGram

- Пакет: `org.furrygram.messenger` — ставится **рядом** с официальным Telegram.
- Тема: тёмная, с нежными розово-красными акцентами.
- Иконка: минималистичная лиса/волк или лапка (см. `assets/icon/`).
- Сборка: **GitHub Actions**, компьютер не нужен.

## Статус

Каркас проекта. Первая цель — собрать и подписать APK в CI и перекрасить клиент.
Дальше функции добавляются по одной, каждая отдельной сборкой — см.
[docs/ROADMAP.md](docs/ROADMAP.md).

## Что в репозитории

| Путь | Что это |
|---|---|
| `.github/workflows/build.yml` | автосборка APK (lite, arm64) |
| `.github/workflows/keystore.yml` | одноразовая генерация ключа подписи |
| `API_KEYS.example` | шаблон файла с ключами (сам `API_KEYS` не коммитится) |
| `docs/CI.md` | секреты, запуск сборки, разбор ошибок |
| `docs/ROADMAP.md` | этапы и список функций |
| `docs/FEATURES.md` | как реализовывать фичи (точки в коде Telegram) |
| `docs/REBRAND.md` | чек-лист переименования и оформления |
| `assets/icon/` | иконка приложения |

## Сборка

1. Форкнуть [exteraGram](https://github.com/exteraSquad/exteraGram) в свой аккаунт.
2. Скопировать в форк файлы из этого каталога (workflow, docs, API_KEYS.example).
3. Добавить секреты репозитория: `APP_ID`, `APP_HASH`, `KEYSTORE_PASSWORD`,
   `KEYSTORE_BASE64`, `KEY_ALIAS`, `KEY_PASSWORD`. Подробно — [docs/CI.md](docs/CI.md).
4. Actions → **Build FurrGram** → Run workflow. APK появится в артефактах запуска.

Локальная сборка (если появится ноутбук):

```bash
./gradlew :TMessagesProj:assembleLiteArm64Release
```

## Лицензия

GPL-3.0-or-later, как у exteraGram и Telegram. Дополнительные условия exteraGram
(атрибуция и запрет выдавать форк за оригинал) соблюдаются: клиент называется
FurrGram, в «О приложении» остаётся ссылка на exteraGram.

См. также [ATTRIBUTION.md](ATTRIBUTION.md).
