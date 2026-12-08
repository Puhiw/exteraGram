# Как делать фичи

Точки в коде ниже — ориентиры по исходникам Telegram/exteraGram. Перед правкой
всегда проверяй актуальные имена: Telegram переписывает классы между версиями.
Пути даны от корня форка.

## 1. Стример-режим

Скрывает номер телефона и (опционально) юзернейм в интерфейсе.

- Настройки: `com.exteragram.messenger.preferences.*` — добавить свой раздел
  (или отдельный экран, как в MargyGram).
- Маскировка: единая функция `mask(String)` возвращает `+7 ••• ••• 12 34` или
  `@••••••`. Применять в:
  - `ProfileActivity` / `ProfileActivity2` (номер в профиле);
  - `SettingsActivity` (номер в настройках);
  - `PrivacySettingsActivity`;
  - `LoginActivity` (код страны/номер);
  - `ChatAttachAlert`? нет — только там, где номер показывается.
- Юзернейм: `MessagesController.getUser`/`UserObject.username`, вывод в
  `ProfileActivity` и `ChatActivity` (заголовок).

Оценка: 1–2 дня. Риск низкий.

## 2. Призрак (ghost mode)

Отдельные переключатели:

- **не показывать «онлайн»** — не отправлять `account.updateStatus(offline)`
  при уходе в фон; проще: перехватить `MessagesController.updateCurrentUserStatus`
  (или место вызова `AccountInstance.getConnectionsManager().sendRequest(...)`).
- **не показывать «печатает»** — не вызывать `messages.setTyping` в
  `MessagesController.sendTyping` / `SendMessagesHelper`.
- **не отправлять прочтение** — блокировать `messages.readHistory`,
  `messages.readEncryptedHistory`, `messages.readMessageContents` (вызовы из
  `MessagesController.markDialogAsRead`, `markMessageAsRead`).
- **не показывать «был(а)»** — локально скрывать `status` в `ChatActivity`.

Все проверки — через один класс `GhostController.isEnabled(GhostFeature)`.
Важно: при выключенном режиме поведение должно быть ровно как раньше.

Оценка: 2–3 дня. Риск средний (легко сломать счётчики непрочитанного).

## 3. История редактирования

При входящем `updateEditMessage` / `updateEditChannelMessage` старая версия
текста ещё доступна до применения апдейта.

- Хук: `MessagesController.processUpdateArray` (ветка edit) — до вызова
  `MessagesStorage.updateMessage`/`putMessages` сохранить старую версию.
- Таблица Room `message_edges`:

```
id INTEGER PK AUTOINCREMENT
dialog_id INTEGER
message_id INTEGER
edit_date INTEGER
old_text TEXT
old_entities TEXT
```

- UI: пункт «История изменений» в меню сообщения (только если записи есть),
  экран со списком версий и датами.
- Настройка: включить/выключить, лимит версий на сообщение.

Оценка: 2–3 дня.

## 4. Антиудаление с локальной БД

Самый ценный и самый сложный пункт. Делаем **надёжно**, а не «как получится»:

1. **Перехват.** Входящие удаления приходят в `processUpdateArray` как
   `TLRPC.TL_updateDeleteMessages` / `TLRPC.TL_updateDeleteChannelMessages`.
   До удаления из локальной БД сохранить копию сообщений.
2. **Хранилище.** Room (зависимость уже есть в exteraGram? проверить; если нет —
   `androidx.room:room-runtime` + `room-compiler`). Таблица:

```
deleted_messages
id INTEGER PK AUTOINCREMENT
dialog_id INTEGER
message_id INTEGER
saved_at INTEGER
date INTEGER
from_id INTEGER
text TEXT
entities TEXT
media_type INTEGER
media_json TEXT      -- file id, размер, имя, mime
reply_to_id INTEGER
deleted_by INTEGER NULL
restored INTEGER DEFAULT 0
```

3. **Чистка.** Не хранить вечно: лимит по размеру/возрасту, настройка «хранить
   N дней», ручная очистка. Медиа не качать сразу — хранить ссылку и
   подгружать по запросу.
4. **UI.** Раздел «Удалённые» (по чатам и общий список):
   - восстановить текст в «Избранное»;
   - скопировать;
   - открыть чат на этом сообщении (если диалог ещё существует);
   - удалить запись.
5. **Опционально (позже).** Показ удалённых прямо в чате серым блоком — это
   инъекция в список сообщений, сложнее и хрупче; начинать не с этого.

Правовые/этические заметки: фича сохраняет то, что собеседник удалил у себя.
В настройках — предупреждение и выключено по умолчанию. Приватность: БД только
на устройстве, без синхронизации.

Оценка: 5–10 дней. Риск высокий, делать после призрака и истории правок.

## 5. Локальный Premium

Проверить, есть ли уже в exteraGram (в Nekogram/NekoX он был). Если нет:

- единая точка `isPremium()` (в `UserConfig` или `UserObject`);
- серверные проверки не трогаем — только клиентские лимиты/косметика;
- в настройках честная подпись: «локально, сервер об этом не знает».

Оценка: 1–3 дня. Риск средний: часть фич без сервера не работает.

## 6. Переводчик

Сначала проверить встроенный перевод Telegram (`messages.translateText`,
класс `Translator`/`TranslateController`). Если exteraGram его уже показывает —
работы нет. Если нет — добавить пункт «Перевести» в меню сообщения и экран
результата.

## 7. Иконки и тема

- `TMessagesProj/src/main/res-appicons/` — альтернативные иконки приложения
  (в exteraGram это уже поддерживается).
- `TMessagesProj/src/main/res/values/strings.xml` — `AppName`.
- `TMessagesProj/src/main/res/values/colors.xml` и тема Night: акцент
  `#E86A8A`, фон `#161114`, поверхности `#221A1E`.
- Боковое меню: иконки пунктов — `R.drawable.msg_*` (`msg_menu_*`), заменить на
  свои drawable (вектор), не меняя id.
- Иконка приложения: `mipmap-*/ic_launcher*`, adaptive icon
  (`mipmap-anydpi-v26/ic_launcher.xml`), monochrome для Android 13+.

## Чего избегать

- Не менять Java-пакет `org.telegram.messenger` — он зашит в JNI. Меняется
  только `applicationId` (`APP_PACKAGE`).
- Не трогать подпись/ключи в коде.
- Любую фичу добавлять за флагом, чтобы можно было отключить без отката.
