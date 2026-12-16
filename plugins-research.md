# Дослідження: ТОП-20 AI-плагінів

**Моя задача:** робота старшого механіка-інженера в міжнародній компанії, де спілкуються англійською: облік поломок і ремонтних заявок, нагадування та підтвердження, великі обсяги PDF, Excel, Word і звітів.

**Дата перевірки:** 16 грудня 2026 року.

## Як я відбирав плагіни

- Плагіном вважаю інструмент, який підключається до AI-системи або вбудовує її в робочу програму: плагін ChatGPT, конектор Claude (MCP), надбудову для Excel чи Word. Звичайні сайти й чатботи до списку не входять.
- Усі сервіси мають англійський інтерфейс.
- Інтеграцію перевірено за каталогом Claude, довідкою чи сайтом розробника або переліком плагінів ChatGPT.
- У колонці «AI-система» вказано лише системи, для яких знайдено підтвердження. Плагін може працювати і в інших.
- Якщо ціну не вдалося підтвердити, так і написано. Доступ до самої AI-системи оплачується окремо за її тарифом.

## Порівняльна таблиця

| № | Назва плагіна | AI-система | Можливості та приклад застосування | Умови доступу | Посилання |
|---|---|---|---|---|---|
| 1 | MaintainX | ChatGPT, Claude | Система обліку ремонтів (CMMS): заявки, обладнання, запчастини, плани обслуговування. Через AI дані можна лише читати, заявки створюють у самій системі. *Приклад:* «What work orders are open or overdue? Group by priority». | Умовно безкоштовний: Basic $0, Essential від $20 за користувача на місяць. Для AI потрібен план із MaintainX Assist | [Довідка](https://help.getmaintainx.com/build/mcp/about-mcp), [тарифи](https://www.getmaintainx.com/pricing) |
| 2 | Atlassian (Jira, Confluence) | ChatGPT, Claude | Створення й оновлення заявок, пошук у базі знань. *Приклад:* створити заявку «Pump P-102 leaking» і призначити виконавця. | Умовно безкоштовний: Jira Service Management безкоштовна для 3 агентів, далі від $21.50 за агента на місяць | [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a83901dde988191b3f3cefdcc19acfa), [Claude](https://claude.com/marketplace/connectors/atlassian), [тарифи](https://www.atlassian.com/software/jira/service-management/pricing) |
| 3 | monday.com | Claude | Дошки робіт, відповідальні, строки, погодження. *Приклад:* показати всі ремонти, що чекають на підтвердження. | Умовно безкоштовний: Free до 2 користувачів, далі від €9 за місце на місяць за річної оплати | [Claude](https://claude.com/marketplace/connectors/monday) |
| 4 | Process Street | ChatGPT, Claude | Чеклісти й процедури з погодженнями та історією виконання. *Приклад:* запустити чекліст планового огляду компресора. | Платний: 14 днів безкоштовно | [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6afc11684f388191a12ab24d96a0457c), [Claude](https://claude.com/marketplace/connectors/process-street), [тарифи](https://www.process.st/pricing/) |
| 5 | Jotform | ChatGPT, Claude | Створення форм і аналіз відповідей. *Приклад:* форма «Report a breakdown», а AI зводить усі повідомлення за тиждень. | Умовно безкоштовний: 5 форм і 100 відповідей на місяць, далі від $34 на місяць за річної оплати | [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6940945609248191a4986e5d23cb2529), [Claude](https://claude.com/marketplace/connectors/jotform), [тарифи](https://www.jotform.com/pricing/) |
| 6 | Outlook Email | ChatGPT | Пошук, читання, чернетки та надсилання листів. *Приклад:* знайти листи без відповіді та підготувати ввічливе нагадування англійською. | Потрібен акаунт Microsoft; окрему ціну не підтверджено, робочий акаунт може потребувати дозволу IT | [ChatGPT](https://chatgpt.com/plugins/plugin_connector_1p_6bcb5879c73c819196abc70016166099) |
| 7 | Outlook Calendar | ChatGPT | Перегляд і керування розкладом. *Приклад:* запланувати зупинку обладнання та запросити учасників. | Потрібен акаунт Microsoft; окрему ціну не підтверджено | [ChatGPT](https://chatgpt.com/plugins/plugin_connector_1p_fd0f4f41caa88191a9456514bbffa06d) |
| 8 | Microsoft Teams | ChatGPT | Підсумки чатів і подальші дії. *Приклад:* зібрати з чату зміни, що зламалося і хто взявся ремонтувати. | Потрібен робочий акаунт Microsoft і дозвіл IT; окрему ціну не підтверджено | [ChatGPT](https://chatgpt.com/plugins/plugin_connector_1p_eba8b52fe53881918408d4b46b957644) |
| 9 | Microsoft 365 | Claude | Пошук одразу в SharePoint, OneDrive, Outlook і Teams. *Приклад:* зібрати всю історію ремонту насоса з листів, чатів і файлів. | Умовно безкоштовний: конектор доступний і на Claude Free; потрібен акаунт Microsoft | [Claude](https://claude.com/marketplace/connectors/microsoft-365) |
| 10 | Todoist | ChatGPT, Claude, Gemini | Особисті задачі, строки, нагадування. *Приклад:* «Remind me on Friday to confirm the spare parts order». | Умовно безкоштовний: план Beginner і платні Pro та Business | [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6943b73823548191a9f9216c6790c453), [Claude](https://claude.com/marketplace/connectors/todoist) |
| 11 | ChatGPT for Excel | ChatGPT у Microsoft Excel | Офіційна надбудова: аналіз таблиць і формули просто в книзі. *Приклад:* порахувати простої кожної машини за квартал. | Умовно безкоштовний: доступний на всіх планах ChatGPT, зокрема Free, ліміти залежать від плану | [Microsoft Marketplace](https://marketplace.microsoft.com/en-us/product/office/WA200010215) |
| 12 | Claude for Excel | Claude у Microsoft Excel | Питання до книги, зміна й заповнення таблиць. *Приклад:* знайти помилки у формулах великого звіту. | Платний: плани Claude Pro, Max, Team, Enterprise | [Довідка](https://support.claude.com/en/articles/12650343-use-claude-for-excel) |
| 13 | Claude for Word | Claude у Microsoft Word | Питання до документа, редагування, заповнення шаблонів у його стилі. *Приклад:* заповнити шаблон звіту про несправність. | Платний: плани Claude Pro, Max, Team, Enterprise | [Довідка](https://claude.com/docs/office-agents/word) |
| 14 | Smartsheet | Claude | Таблиці з проєктами, строками та діаграмами. *Приклад:* показати прострочені роботи з плану капітального ремонту. | Платний: від $9 за учасника на місяць за річної оплати, є безкоштовна проба | [Claude](https://claude.com/marketplace/connectors/smartsheet), [тарифи](https://www.smartsheet.com/pricing) |
| 15 | Airtable | ChatGPT, Claude | База записів: пошук, створення, оновлення. *Приклад:* вести реєстр обладнання та запчастин. | Умовно безкоштовний: є план Free | [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_693ca6ce2db08191bb52d66743c65184), [Claude](https://claude.com/marketplace/connectors/airtable), [тарифи](https://www.airtable.com/pricing) |
| 16 | SharePoint | ChatGPT | Пошук і підсумки корпоративних документів. *Приклад:* знайти чинну інструкцію та виписати моменти затягування. | Потрібен робочий акаунт Microsoft і дозвіл IT; окрему ціну не підтверджено | [ChatGPT](https://chatgpt.com/plugins/plugin_connector_1p_dca009ae2c848191ae14df3a47c5e7fd) |
| 17 | Adobe Acrobat | ChatGPT | Редагування PDF, сторінки, приховування даних. *Приклад:* об'єднати акти ремонту в один файл. | Безкоштовний за довідкою Adobe; є регіональні обмеження (одна з версій довідки виключає ЄЕЗ, Швейцарію та Велику Британію) | [Довідка Adobe](https://helpx.adobe.com/acrobat/web/use-acrobat-extensions/acrobat-for-chatgpt/overview.html) |
| 18 | PDF Tools | Claude (Claude Desktop) | Пошук, витяг даних, форми, об'єднання та порівняння PDF на власному комп'ютері. *Приклад:* порівняти дві редакції інструкції. | Ціну не підтверджено | [Claude](https://claude.com/marketplace/connectors/pdf-tools) |
| 19 | GetSearchablePDF | Claude | Додає текстовий шар до сканів. *Приклад:* зробити старі скановані паспорти обладнання доступними для пошуку. | Умовно безкоштовний: 10 сторінок на 7 днів, далі від $9 на місяць | [Claude](https://claude.com/marketplace/connectors/getsearchablepdf), [тарифи](https://getsearchablepdf.com) |
| 20 | DeepL | ChatGPT, Claude, Microsoft Copilot | Переклад документів, виправлення та перефразування тексту. *Приклад:* перекласти інструкцію виробника й перевірити свій лист англійською. | Умовно безкоштовний: DeepL Free і платні плани | [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a4df46ad864819185a140122a0f835d), [Claude](https://claude.com/marketplace/connectors/deepl), [документація](https://developers.deepl.com/docs/mcp) |

## ТОП-3

### 1. MaintainX

Створений саме для технічного обслуговування: в одному місці заявки, обладнання, запчастини та плани робіт. AI може на початку зміни показати відкриті й прострочені заявки, а в кінці скласти звіт для наступної зміни. Обмеження: через AI дані поки що лише читаються, а підключення доступне не на всіх планах.

### 2. Outlook Email

Більшість нагадувань і підтверджень проходить поштою. Плагін знаходить листи без відповіді, готує нагадування правильною англійською та може їх надіслати. Окрема система для цього не потрібна.

### 3. ChatGPT for Excel

Працює просто у файлі Excel, тому великий звіт не треба копіювати в чат. Допомагає з формулами, підсумками та пошуком закономірностей у поломках. Доступний навіть на безкоштовному плані ChatGPT.

## Висновок

Для моєї роботи потрібен не один плагін, а зв'язка: MaintainX зберігає заявки, Outlook нагадує людям, Excel дає звіт, а SharePoint і PDF-інструменти допомагають знайти потрібну інструкцію.

Перед підключенням робочої пошти, файлів або заявок потрібен дозвіл IT-відділу: плагін отримує доступ до даних компанії.
