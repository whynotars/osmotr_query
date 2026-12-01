# ANALYSIS_OSMOTR — разбор worse_query для PhoneOsmotr (01.12.2026)

Источник: github.com/forcequitOS/worse_query (main, скачан 01.12.2026)
Лицензия: **GPLv3** — наш форк обязан оставаться GPL; для внутреннего
использования (не распространяем наружу) — свободно. Автор: Taj C (forcequit).

## 1. Что это
PoC sandbox escape для iOS 26.0–26.7.2 / 27.2. НЕ джейлбрейк, только чтение.
Преемник bad_query. Требует у приложения entitlement **App Group**
(в оригинале `group.cc.forcequit.worse-query` — мы заменим на свой).

## 2. Доступные пути (README + код)
```
/var/mobile/Containers/Data/Application/*      — контейнеры ВСЕХ сторонних приложений
/var/mobile/Containers/Shared/AppGroup/*       — общие группы (включая чужие!)
/var/mobile/Containers/Data/InternalDaemon/*   — данные внутренних демонов
/var/mobile/Containers/Data/PluginKitPlugin/*  — виджеты и share-расширения
/var/containers/Data/System + Shared/SystemGroup/* — только iOS 27
```
→ Это ШИРЕ, чем считали: не только приложения, но и AppGroup-контейнеры
(например, общий кэш клавиатур/расширений) и данные плагинов.

## 3. Механизм (worse_query.m, ~120 строк, полностью понятен)
1. Приложение со своим App Group вызывает приватный API containermanagerd
   (dlopen libsystem_containermanager.dylib: container_query_* + sandbox token).
2. ПЕРЕД запросом подменяет `AppGroup/Library/Caches` симлинком на ЦЕЛЬ
   (например, контейнер Telegram).
3. containermanagerd выдаёт sandbox-расширение на «свой» Caches, а ядро
   открывает доступ туда, куда указывает симлинк.
4. consume_extension() → у приложения полные права чтения на ЦЕЛЬ.
5. worse_query_release() → release, симлинк удаляется (clean_symlink).
Флаги: на iOS 26 для AppGroup-целей нужен alt_flags (0x8…), иначе 0x80….
Ошибки кодируются -1…-6 (в т.ч. «kernel refused extension issue»).

## 4. Обнаружение контейнеров (pathleak.m + ContentView.swift)
- pathleak(): брутфорс inode 1..baseline через fsgetpath(), фильтр по префиксу
  → находит UUID-папки контейнеров. Медленно («insanely slow»), но надёжно.
  Baseline-inode берётся из тестового файла в tmp (уже реализовано в UI).
- bundle id узнаётся через xattr `com.apple.containermanager.identifier`
  на папке контейнера (после consume extension) — уже реализовано в leakPaths().
- listPaths() (parentdir) — быстрее, но работает не везде (AppGroup/System на 27.x).

## 5. Чего НЕТ в PoC (и что делаем мы)
PoC даёт только: consume/release расширения, листинг путей, ShareLink
(«Share Contents» — ручной шаринг папки через системный шит).
**Автоматической выгрузки данных нет.** → Наш форк «osmotr_query»:

1. Свой App Group: `group.<наш.домен>.osmotr` (регистрируется в developer-портале
   платного аккаунта; в форке заменить строку + в ContentView).
2. Кнопка «Dump app»: выбор bundle id (или «все») →
   pathleak → фильтр по xattr → consume extension → РЕКУРСИВНОЕ копирование
   контейнера в СВОИ Documents/dumps/<bundle_id>/ → release → лог.
   (Копирование в свои Documents НЕ требует эскейпа — там свои права.)
3. Прогресс на экране + JSON-манифест (пути, размеры, время, версия iOS).
4. На PhoneOsmotr (Windows): afcclient HouseArrest по bundle id форка →
   pull Documents/dumps/* → папка осмотра → SHA-256 → протокол.
5. Гейт по версии iOS: ideviceinfo ProductVersion ∈ [26.0–26.7.2] ∪ [27.2]
   (у нас уже определяется в карточке iPhone).

## 6. Сборка/подпись/установка (блокеры)
- Сборка: Mac + Xcode 26 (один раз; форк собирается как обычное SwiftUI-приложение).
- Подпись: платный Apple Developer ($99/год) + зарегистрированная App Group.
  Xcode на Mac ставит прямо по USB → получаем подписанный .ipa (срок 1 год).
- Установка потом без Mac: подписанный .ipa + любой локальный установщик
  (3uTools install уже-подписанного — локально, без его серверов подписи).
- На телефоне: Developer Mode + «Доверять» (изменения телефона →
  разрешение заказчика → «Алоҳида қайдлар»).
- Проверить при сборке: Минимальная цель iOS 26,capability App Groups,
  стандартная команда pod-зависимостей НЕТ (чистый Foundation/SwiftUI — сборка простая).

## 7. Что даст нам форк (данные)
- Telegram: секретные чаты (хранятся только локально), медиа-кэш, локальные БД.
- WhatsApp: ChatStorage.sqlite + медиа БЕЗ включения шифрованного бэкапа
  (минус единственное изменение настроек телефона).
- Файлы с isExcludedFromBackup: сканеры, офисные, vault-приложения.
- AppGroup/PluginKit: кэши клавиатур, расширений, виджетов.
- WebKit/Cookies контейнеров: сессионные токены веб-входов.
- НЕ даёт: Keychain (Signal/Chrome-пароли/банки остаются зашифрованы),
  системные /var/mobile/Library (sms.db, звонки, Safari — и так есть в
  шифрованном бэкапе).

## 8. Риски/юридика
- GPLv3: не распространять комплект наружу с форком без исходников форка.
- Установка = изменение телефона: ТОЛЬКО тестовые, разрешение заказчика,
  фиксация в «Алоҳида қайдлар» (установка, Developer Mode, следы приложения).
- Apple может закрыть баг в любом патче 26.x/27.x — модуль обязан проверять
  версию и честно отказывать.

## 9. Статус
- [x] Исходники скачаны и изучены (01.12.2026) → PhoneTools\worse_query-main\
- [ ] Mac-сессия: форк + сборка .ipa (блокер №1)
- [ ] Платный Apple Developer (блокер №2)
- [ ] Тестовый телефон + разрешение заказчика
- [ ] Форк osmotr_query (я делаю после Mac-сессии, правки ~150 строк Swift/ObjC)
- [ ] Модуль в PhoneOsmotr (галочка на вкладке iPhone, по образцу Android)
