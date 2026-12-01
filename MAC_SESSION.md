# MAC SESSION — сборка osmotr_query (одностраничная инструкция)

Что взял с собой: папку `osmotr_query_fork` (флешка). iPhone тестовый + кабель.

1. Установи Xcode (App Store), открой, прими лицензию.
2. Xcode → Settings (⌘,) → Accounts → «+» → войди своим Apple ID
   (бесплатного хватает). Появится «Personal Team».
3. Открой `osmotr_query_fork/worse_query.xcodeproj`.
4. Слева выбери проект worse_query → TARGET worse_query → вкладка
   «Signing & Capabilities»:
   - ✅ Automatically manage signing
   - Team: выбери свой Personal Team
   - Если Xcode ругается на App Group `group.zz.osmotr.query` —
     сфотографируй текст ошибки и отправь агенту (правится за минуту).
5. Подключи ТЕСТОВЫЙ iPhone кабелем. На телефоне:
   Настройки → Конфиденциальность и безопасность → Developer Mode → ВКЛ
   (попросит перезагрузку). При первом запуске из Xcode нажать «Trust».
6. Сверху в Xcode выбери устройство (свой iPhone) и нажми ▶ (Run).
   Приложение «osmotr_query» встанет и откроется.
7. Проверка (на тестовом телефоне):
   - на экране должно быть зелёное/оранжевое «версия iOS в диапазоне»
     (если красное «не поддерживается» — версия iOS вне 26.0–26.7.2/27.2);
   - нажми «DUMP: все контейнеры приложений → Documents/dumps»
     — пойдёт поиск (несколько минут) и копирование;
   - в Log появятся строки `[dump] ... bundle_id ... ok: X МБ`;
   - в конце: `[dump] ГОТОВО: N контейнеров`.
8. Забрать .ipa для будущих установок с Windows:
   - в Xcode: Product → Build (если ещё не), затем в навигаторе слева
     Products → worse_query.app → Right-click → Show in Finder;
   - в Finder: создать папку `Payload`, положить туда `worse_query.app`,
     заzipовать папку Payload → переименовать zip в `osmotr_query.ipa`
     (это unsigned-контейнер — подпишем на Windows через Sideloadly);
   - скинуть `osmotr_query.ipa` + всю папку форка на флешку.
9. Готово. Mac больше не нужен (только для переустановки раз в 7 дней
   через Xcode, если Sideloadly-путь не сработает).

⚠ Тестовый телефон, разрешение владельца, факт установки — в «Алоҳида қайдлар».
