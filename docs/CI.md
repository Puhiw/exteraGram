# Сборка через GitHub Actions

Сборка идёт на серверах GitHub, телефон нужен только для запуска и установки APK.

## 1. Что должно быть в репозитории

- `.github/workflows/build.yml`
- `.github/workflows/keystore.yml`
- `API_KEYS.example` (сам `API_KEYS` создаётся в CI из секретов)

## 2. Секреты репозитория

Settings → Secrets and variables → Actions → New repository secret:

| Секрет | Значение |
|---|---|
| `APP_ID` | `api_id` с https://my.telegram.org |
| `APP_HASH` | `api_hash` оттуда же |
| `MAPS_V2_API` | ключ Google Maps (можно `none`, если карты не нужны) |
| `KEYSTORE_PASSWORD` | пароль хранилища ключей |
| `KEY_ALIAS` | `furrgram` |
| `KEY_PASSWORD` | пароль ключа (обычно тот же) |
| `KEYSTORE_BASE64` | сам `.jks`, закодированный в base64 |

`API_KEYS` и `.jks` **не коммитятся** — они попадают в сборку только из секретов.

## 3. Ключ подписи (один раз)

1. Создать секрет `KEYSTORE_PASSWORD` (любой длинный пароль).
2. Actions → **Generate signing key** → Run workflow.
3. Открыть summary запуска, скопировать base64 целиком.
4. Добавить его как секрет `KEYSTORE_BASE64`, а `KEY_ALIAS` = `furrgram`,
   `KEY_PASSWORD` = тот же пароль.
5. **Удалить запуск и артефакт** (в публичном репозитории summary видят все).
   Лучше делать это, пока репозиторий приватный.

Если ключ утёк — сгенерировать новый; обновления придётся ставить поверх
(подпись не совпадёт), либо переустановить приложение.

## 4. Запуск сборки

Actions → **Build FurrGram** → Run workflow.

- Собирается `assembleLiteArm64Release` (без Python-плагинов, arm64).
- APK — в артефакте `FurrGram-lite-arm64` (скачивается как zip).
- Первая сборка долгая (скачивание NDK/SDK и нативная компиляция): 40–90 минут.
  Дальше быстрее за счёт кешей.

## 5. Когда включать плагины (full)

Flavor `full` требует Python 3.11 и подмодуль `plugins-pysdk`. Тогда:

1. В workflow добавить `actions/setup-python@v5` с `python-version: '3.11'`.
2. Подмодули уже клонируются (`submodules: recursive`).
3. Команда сборки: `:TMessagesProj:assembleFullArm64Release`.

Начинать с `lite`: меньше точек отказа, ядро функций от этого не зависит.

## 6. Типичные ошибки

| Симптом | Причина/решение |
|---|---|
| `SDK location not found` | не выполнился `setup-android` или нет `sdkmanager` |
| `NDK not configured` | не установлен `ndk;29.0.14206865` — проверить лог установки |
| `No space left on device` | шаг `free-disk-space` не сработал; уменьшить flavor/ABI |
| `Keystore was tampered` | неверный `KEYSTORE_BASE64` или пароль |
| `APP_ID` пустой | не задан секрет `APP_ID`/`APP_HASH` |
| Ошибка подписи `apksigner` | не совпадают `KEY_ALIAS`/`KEY_PASSWORD` |

## 7. Безопасность

- Секреты доступны только workflow из ветки по умолчанию; форки PR — нет.
- Не выводить секреты в лог (`echo`), кроме одноразового шага с ключом.
- Репозиторий можно держать приватным; GPL требует исходники при раздаче APK —
  публичный форк это закрывает.
