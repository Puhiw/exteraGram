# Переименование в FurrGram

Чек-лист для форка exteraGram. Все пути — от корня репозитория.

## 1. Пакет и версия

`gradle.properties`:

```properties
APP_PACKAGE=org.furrygram.messenger
APP_VERSION_NAME=13.2.2        # оставить версию апстрима
APP_VERSION_CODE=7303          # +1 к апстриму при каждом релизе
```

Java-пакет **не меняем** (`org.telegram.messenger` зашит в JNI). Меняется только
`applicationId` — этого достаточно, чтобы APK ставился рядом с Telegram.

## 2. Имя приложения

- `TMessagesProj/src/main/res/values/strings.xml` → `AppName` = `FurrGram`.
- Проверить `AppNameBeta` и подписи в `AndroidManifest.xml`.
- Поиск остатков: `grep -rn "exteraGram" TMessagesProj/src/main/res/values/`.

## 3. Иконка

- `TMessagesProj/src/main/res-appicons/` — варианты иконки (exteraGram умеет
  переключать их из настроек). Заменить `mipmap-*/ic_launcher.webp`.
- `mipmap-anydpi-v26/ic_launcher.xml` — adaptive icon:
  `foreground` (мордочка/лапка), `background` (тёмный), `monochrome`.
- Безопасные поля: мордочка должна читаться при 48×48 px.

## 4. Тема по умолчанию

- Тёмная тема, акценты: `#E86A8A` (розовый), `#C94B5C` (красный),
  фон `#161114`, панели `#221A1E`, текст `#F3E9EC`.
- Найти, где exteraGram применяет тему при первом запуске (поиск по
  `SharedConfig`/`Theme` и настройкам extera), и поставить свою палитру.
- Не переключать тему насильно после первого запуска: пользователь должен
  иметь возможность выбрать другую.

## 5. Оформление

- Боковое меню: свои иконки `msg_menu_*` (лапки/ушки), те же id.
- Заставка: `drawable`/`mipmap` сплэша, тёмный фон + мордочка.
- «О приложении»: строка «Based on exteraGram» со ссылкой (обязательно по
  лицензии), ниже — авторы FurrGram.

## 6. Служебные тексты

- Название канала обновлений (если появится `version.json`).
- Уведомления: имя приложения берётся из `AppName`.
- `google-services.json`: заменить на свой проект или убрать Firebase
  (иначе push не работает под новым пакетом — это нормально до своего проекта).

## 7. Что оставить как есть

- Копирайты в исходниках exteraGram/Telegram.
- Ссылку на exteraGram в «О приложении».
- Имя и логотип exteraGram не использовать как свои.

## Проверка

1. `grep -rn "com.exteragram.messenger" --include=*.gradle --include=*.xml .`
   — не должно остаться в манифесте/провайдерах.
2. Установка рядом с Telegram: `adb install -r furrgram.apk` не должна ругаться
   на конфликт пакета.
3. Настройки → «О приложении»: FurrGram + ссылка на exteraGram.
