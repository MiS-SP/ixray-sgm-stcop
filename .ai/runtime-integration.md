---
doc_id: stcop.runtime-integration
title: "Runtime STCOP: книги, награды, телохранители и заказы"
kind: reference
status: verified-static
updated: 2026-12-26
topics: [runtime, IXR, registry, service, skill_books, rewards, bodyguards, trader_orders, nimble_orders, b52, robbery, callbacks]
sources: [../scripts/sgm_stcop_skill_books.script, ../scripts/sgm_stcop_skill_book_rewards.script, ../scripts/sgm_stcop_bodyguards.script, ../scripts/sgm_stcop_trader_orders.script, ../configs/gameplay/mod_dialogs_darkvalley_stcop_weapon_orders.xml, ../../ixray-sgm/scripts/sgm_dialogs.script, ../../ixray-sgm/scripts/sgm_trader_orders.script, ../scripts/sgm_stcop_nimble_orders.script, ../scripts/sgm_stcop_death_ammo.script, ../../ixray-sgm/scripts/sgm_g.script, ../../ixray-sgm/scripts/sgm_bodyguards.script]
---

# Runtime STCOP: книги, награды, телохранители и заказы

STCOP использует шесть Lua-скриптов. Код отдельного пакета хранит его weapon/book IDs; базовый SGM предоставляет расширяемые API. Это сохраняет работу SGM при отключённом STCOP. Ни один описанный registry-сервис не является постоянным save storage.

Перед анализом/правкой Lua полностью прочитать [script-performance.md](../../ixray-sgm/.ai/script-performance.md) и правила [AGENTS.md](../AGENTS.md). Справочник функций со ссылками на source — [source-catalog.md](reference/source-catalog.md). Код искать с `repo: "ixray-sgm-stcop"`, эту страницу — с `repo: "ixray-sgm-stcop-docs"`, базовые реализации — с `repo: "ixray-sgm"`.

## Точки входа

| Скрипт | Вход | Роль |
|---|---|---|
| [sgm_stcop_skill_books](../scripts/sgm_stcop_skill_books.script) | `on_game_start()`, публичная `register_skill_books()` | Registry marker STCOP и регистрация карты книг |
| [sgm_stcop_skill_book_rewards](../scripts/sgm_stcop_skill_book_rewards.script) | `on_game_start()` → framework callbacks | Fixed quest/treasure rewards |
| [sgm_stcop_bodyguards](../scripts/sgm_stcop_bodyguards.script) | `on_game_start(data)` | Оружейный catalogue extension для телохранителей |
| [sgm_stcop_trader_orders](../scripts/sgm_stcop_trader_orders.script) | XML `script_text`/`action` | Название и выбор заказного оружия у торговцев SGM |
| [sgm_stcop_nimble_orders](../scripts/sgm_stcop_nimble_orders.script) | XML `action`/`precondition` | Ассортимент и цены заказов Шустрого |
| [sgm_stcop_death_ammo](../scripts/sgm_stcop_death_ammo.script) | `on_game_start()` | Шанс выпадения редких боеприпасов STCOP |

[mod_script_stcop_skill_books.ltx](../configs/mod_script_stcop_skill_books.ltx) также добавляет `sgm_stcop_skill_books` в `[common] script`. Это не устанавливает гарантированный порядок `on_game_start`. Обычные start-функции подхватывает IXR autoloader; hard dependency решается registry queue + immediate apply. После добавления script/start функции нужен полный перезапуск процесса из-за кэша автозагрузчика.

## Шанс выпадения редких боеприпасов STCOP

IXR autoloader запускает [sgm_stcop_death_ammo](../scripts/sgm_stcop_death_ammo.script). Скрипт читает проценты из секции `stcop_corpse_ammo_chance` и один раз оборачивает штатное создание предмета. У IXR есть сигнал для замены всей генерации лута, который уже использует SGM, а события создания отдельного предмета в менеджере нет. Один бросок выполняется после проверки зависимости от оружия и выбора количества. Патч STCOP включает для ВОГ-25П правило [item_dependence_requires_launcher]. Общий менеджер трофеев SGM проверяет наличие подствольника на совместимом оружии до вызова скрипта STCOP. Остальные предметы передаются штатной функции без дополнительного броска. Порядок запуска двух скриптов не влияет на результат, поскольку менеджер получает текущую функцию создания перед обработкой трупа.

## Контракт сервиса книг SGM

Константы объявлены в [sgm_g.script](../../ixray-sgm/scripts/sgm_g.script):

| Константа | Значение |
|---|---|
| `SGM_SKILL_BOOK_REGISTRY_KEY` | `sgm_skill_books` |
| `SGM_SERVICE_KEY` | `service` |
| `SGM_EXTENSIONS_KEY` | `extensions` |
| `SGM_SKILL_BOOKS_READY_EVENT` | `sgm_skill_books_on_ready` |

`initialize_skill_books_framework()` публикует таблицу version 1 в `GetRegistryValue("sgm_skill_books", "service")`. API:

| Поле | Контракт |
|---|---|
| `version` | 1 |
| `set_skill_books(level_name, books)` | Принимает имя уровня и строку/массив книг; нормализует `skill_book_`, отбирает существующие секции и устраняет повторы |
| `register_map(books_by_level)` | Принимает карту level → books; добавляет через общий setter |
| `give_skill_book(section, news, is_general)` | Сохраняет legacy global API; явный section выдаётся один раз, nil выбирает из пулов |

Setter возвращает число добавлений либо false с описанием ошибки. `register_map` возвращает число добавлений либо false для некорректного типа карты. `give_skill_book` не следует использовать как boolean result API: публичная функция не возвращает результат внутренней once-выдачи. Для fixed reward проверяется `*_given` info portion.

База после публикации читает queued maps из `extensions`, применяет их и посылает ready event. Intercept `sgm_skill_books_on_ready` с аргументом `service_table` зарегистрирован в [__ixr_override_signals_intercepts.script](../../ixray-sgm/scripts/__ixr_override_signals_intercepts.script).

## Почему карта STCOP намеренно пустая

В `sgm_stcop_skill_books` таблица `books_by_level = {}` — текущий дизайн, а не пропущенное содержимое. Книги STCOP являются фиксированными квестовыми/тайниковыми наградами. Добавление их в random location pools позволило бы раннему случайному выпадению поглотить позднюю награду.

`register_skill_books()`:

1. Проверяет наличие API `IsModuleLoaded` и модуля `ixr_registry`; при отсутствии возвращает false.
2. Получает `extensions`, восстанавливает table при несовместимом значении.
3. Записывает `extensions.stcop = books_by_level`.
4. Если service уже существует и имеет `register_map`, применяет карту немедленно.
5. После успешного immediate apply посылает ready event.
6. Возвращает true после успешной постановки в очередь, даже если service ещё не опубликован.

Условие `register_map` проверяет именно результат false: ноль добавленных книг является успешной регистрацией пустой карты. Маркер `extensions.stcop` нужен fixed-reward consumer для обнаружения активного расширения.

Оба порядка поддерживаются конструкцией: extension-first оставляет queue для базы; service-first применяет карту сразу. Повторный вызов записывает тот же ключ и не добавляет дубликаты книг; ready event может прийти повторно, поэтому downstream handlers должны быть идемпотентны.

## Fixed rewards: источник истины и жизненный цикл

`sgm_stcop_skill_book_rewards` содержит локальную таблицу `rewards`: каждый элемент задаёт `info` и массив `books`. Точный полный перечень находится в [исходнике](../scripts/sgm_stcop_skill_book_rewards.script). Representative mappings:

| Сюжетный флаг | Книги |
|---|---|
| `esc_lull_before_borax_complete` | `skill_book_aps`, `skill_book_tt33` |
| `esc_blockpost_protection_complete` | `skill_book_kedr`, `skill_book_kiparis` |
| `jup_beat_from_monsters_complete` | `skill_book_saiga`, `skill_book_vepr` |
| `mil_defence_b7_monsters_is_dead` | `skill_book_m16`, `skill_book_m4` |
| `pri_b35_reward_given` | `skill_book_m24`, `skill_book_sv98` |
| `stcop_zat_unique_treasure_1_opened` | `skill_book_scar`, `skill_book_m98b` |
| `stcop_zat_unique_treasure_2_opened` | `skill_book_ak12`, `skill_book_mk14` |
| `stcop_jup_unique_treasure_1_opened` | `skill_book_dvl10`, `skill_book_l96` |
| `stcop_jup_unique_treasure_2_opened` | `skill_book_ace52`, `skill_book_fal` |
| `pri_zone_cleaning_complete` | `skill_book_pkp` |

Два выбора флага особенно существенны. `mil_defence_b7_complete` встречается и при провале: reward использует флаг уничтожения всех monster squads. `pri_b35_task_end` возможен при бегстве цели: reward использует успешный `pri_b35_reward_given`. Замена их общими «завершено» флагами меняет условия награды.

`get_skill_book_service()` требует загруженный registry, table `extensions.stcop` и service с функцией `give_skill_book`. `process_rewards()` завершается без обработки до наличия `db.actor` и service. `processing_rewards` защищает от вложенного повторного прохода, когда выдача info portion сама вызывает info callback.

Для неразрешённого reward проверяется quest flag. Каждая ещё не выданная книга передаётся в `service.give_skill_book(section, true)`; завершённость определяется `reward_is_resolved()`, то есть наличием всех `section .. "_given"`. Module-local `reward.resolved` — runtime ускорение, а постоянное доказательство выдачи — info portions.

## Колбэки наград

`on_game_start()` регистрирует стабильные именованные функции:

| Событие | Handler | Что разрешает |
|---|---|---|
| `sgm_skill_books_on_ready` | `on_skill_books_ready` | Отложенную готовность сервиса |
| `on_game_load` | `on_game_load` | Выполненные флаги после загрузки |
| `actor_on_info_callback` | `on_actor_info` | Новое сюжетное условие |
| `actor_on_item_take_from_box` | `on_take_item_from_box(box)` | Fallback открытия кодового тайника |

После регистрации сразу вызывается `process_rewards()`. Отдельного `actor_on_update` polling нет. Повторный callback безопасен за счёт once-info checks и защиты от вложенной обработки. Не заменять обработчики новыми анонимными closures при каждом start: framework set дедуплицирует стабильные ссылки, а не эквивалентный текст функций.

## Предмет книги, skill binding и кодовый тайник

[mod_system_stcop_skill_books.ltx](../configs/mod_system_stcop_skill_books.ltx) объявляет `[skill_book_*]:skill_book`, локализованные `inv_name`/`description`, `skill_target = wpn_*` и дополняет `[keep_items]`. Weapon `increasing_skill_info` и `weapon_type` находятся у владельца оружия, а не в этом item-file.

Тексты принадлежат [st_sgm_stcop_skill_books.xml](../configs/text/rus/st_sgm_stcop_skill_books.xml). [mod_extended_portations_stcop.xml](../configs/gameplay/mod_extended_portations_stcop.xml) добавляет свои info IDs, в том числе четыре `stcop_*_unique_treasure_*_opened`. При добавлении новой книги проверить доступность всех потребляемых/выданных info IDs во всём активном стеке; наличие item section само по себе этого не доказывает.

Четыре `configs/scripts/SGM/{zaton,jupiter}/unique_treasures/mod_*_stcop.ltx` меняют `[ph_universal] treasure_object_code_action` на выдачу соответствующего open-info. Fallback handler получает story ID контейнера через `get_object_story_id(box:id())`; первый взятый предмет из одного из четырёх известных контейнеров записывает open-info, если его ещё нет. Это поддерживает saves, где другой аддон заменил custom_data тайника. Handler не считает любой открытый контейнер STCOP-тайником.

## Телохранители: оборудование через registry

[sgm_stcop_bodyguards.script](../scripts/sgm_stcop_bodyguards.script) хранит явный set `ROOTS` weapon families. `build_catalogue()` обходит эффективный `system_ini()`; вариант определяется по `parent_section`, а при отсутствии — по собственной секции.

Фильтры:

- root должен быть разрешён в `ROOTS`;
- исключается `pri_a17_gauss_rifle`;
- исключается `quest_item = true`;
- нужны `class` и `slot`, class начинается с `WP_`;
- slot 1 даёт `kind = "pistol"`, slot 2 — `kind = "rifle"`.

Публикация: `GetRegistryValue("sgm_bodyguards", SGM_EXTENSIONS_KEY, {})` → `maps.stcop = entries` → `SetRegistryValue`. Если service уже есть и `version == 1`, вызывается `service.register_equipment("stcop", entries)`. Module-local `registered` предотвращает повторную регистрацию этим startup.

Базовый [sgm_bodyguards.register_equipment(extension_id, entries)](../../ixray-sgm/scripts/sgm_bodyguards.script) принимает карту section → `{kind=...}`. До готовности gameplay INI он откладывает записи; после готовности разрешает metadata и пересобирает каталог. Сервис принимает `pistol`, `rifle`, `medkit`; STCOP передаёт только оружейные виды. Порядок extension IDs при сборке каталога сортируется в базе.

Нельзя напрямую менять local catalogue базы, выводить варианты из имени файла или добавлять quest weapons обходом фильтра. Новый root требует проверки effective parent_section всех desired variants. Registry-каталог не сохраняется в .ixr; собственный механизм persistent storage STCOP здесь не создаёт.

## Заказное оружие у торговцев SGM

У двенадцати торговцев STCOP добавляет 139 обычных и 10 специальных предложений. Некоторые модели повторяются у разных продавцов. Всего в этих предложениях 70 секций оружия. IX-Ray строит диалог из `phrase_list` и применяет XMLOverride по имени файла. Там, где `tier5_orders` заменяет реплику `12902`, `weapon_orders` добавляет переходы к ней после замены.

- Пять файлов `mod_*_stcop_weapon_orders.xml` в [configs/gameplay](../configs/gameplay/) связывают обычные предложения с `select_dialog_item`. Например, из ID реплики `stcop_order_wpn_aps` обработчик получает `wpn_aps`, а `get_dialog_item_name` берёт название через `inv_name`. Залог равен 25% базового `cost` с округлением до рубля и минимумом в 1 ₽ до ночной скидки. Вызов `sgm_dialogs.choose_item(item, 0)` не задаёт дополнительный порог ранга. После оплаты у такого заказа есть только общий флаг продавца.
- Для специальных предложений [на Кордоне](../configs/gameplay/mod_dialogs_escape_stcop_tier5_orders.xml), [на Болотах](../configs/gameplay/mod_dialogs_marsh_stcop_tier5_orders.xml), [на Затоне, Юпитере и в Припяти](../configs/gameplay/mod_extended_dialogs_stcop_tier5_orders.xml) обработчики `select_*` используют цену, ранг и предметный флаг из `order_specs`. Вызов `sgm_dialogs.choose_item(spec.item, spec.rank, spec.flag)` передаёт этот флаг в SGM. Его объявление остаётся в [mod_extended_portations_stcop_tier5_orders.xml](../configs/gameplay/mod_extended_portations_stcop_tier5_orders.xml).

У эколога STCOP добавляет ветку «Оружие» рядом с бронёй. В [Тёмной долине](../configs/gameplay/mod_dialogs_darkvalley_stcop_weapon_orders.xml) только STCOP подключает реплику заказа `120` при встрече и после торговли. Реплики `1210` и `133` ведут к оружию или выходу, исключая заглушку брони. У профиля `val_b2_trader` общий флаг называется `val_night_stalker_trader_order`, у `mil_b7_trader` — `mil_night_stalker_trader_order`.

[Обработчики SGM](../../ixray-sgm/scripts/sgm_dialogs.script) применяют ночную скидку в `custom_order` и подтверждают заявку через `order_agree_give_money`. [Модуль заказов SGM](../../ixray-sgm/scripts/sgm_trader_orders.script) устанавливает флаги только после успешной оплаты. XMLOverride не меняет их через `give_info` или `disable_info`. При первом обращении к торговцу после истечения срока (по умолчанию 60 игровых минут) SGM выставляет один экземпляр отдельно от обычной закупки. Выкуп этого экземпляра освобождает место и снимает флаги. За следующий заказ взимается только его залог. Подтверждённая смена невыкупленного заказа через `order_recoil_give_money` стоит 500 ₽, залог за новый заказ оплачивается отдельно.

Каждому предложению соответствует условие `check_trader_order_item(wpn_*)` и секция поставки в [order_traders](../configs/misc/trade/order_traders/). При добавлении модели сверяйте переходы к реплике, условие и секцию поставки у того же продавца, а также обе цены в [обычном и улучшенном списках продажи](../configs/misc/trade/order_traders/mod_default_sections_stcop_trade.ltx). Сценарии рассчитаны на новую игру. Выдача, выкуп и смена требуют проверки в игре.

## Заказы Шустрого при активном STCOP

`sgm_stcop_nimble_orders` переносит STCOP-вариант таблиц `zat_b51`: семь категорий, предоплату, остаточную стоимость и выдаваемые секции. [mod_dialogs_zaton_stcop_nimble_orders.xml](../configs/gameplay/mod_dialogs_zaton_stcop_nimble_orders.xml) точечно заменяет пять фраз двух диалогов Шустрого и направляет только их `action`/`precondition` в этот namespace. Остальные фразы и базовый `dialogs_zaton.script` остаются владельцу SGM.

Для оружейных категорий ожидаются `wpn_fnx45`, `wpn_desert_eagle_nimble`, `wpn_sig220_nimble`; `wpn_pkp`, `wpn_m60`, `wpn_hk21`; `wpn_m4_tac`, `wpn_groza_nimble`, `wpn_vintorez_nimble`; `wpn_l96`, `wpn_vssk`, `wpn_m98b`. Категории брони сохраняют штатные STCOP-наборы. XML-обёртки имеют двухспикерную сигнатуру и загружаются по ссылке из диалога; отдельный startup callback им не нужен.

Тот же XMLOverride перенаправляет четыре точки квеста Коряги/B52: проверку наличия заказного оружия, кражу одного такого оружия и две ветки общего ограбления. Список квестового оружия объединяет двенадцать исходных Nimble-секций SGM и четыре текущие оружейные категории Шустрого без дублей (20 секций). Исходные модели, включая `wpn_fn2000_nimble`, остаются допустимыми: условия встречи Коряги в SGM распознают их, и STCOP не должен отклонять вызванный ими диалог. Этот общий список используется проверкой диалога, передачей одного оружия и ограблением. Ассортимент заказов остаётся в `items_by_category`; совместимость не добавляет старые модели в продажу. Общее ограбление сохраняет также штатные незаказные секции исходного STCoP; броня в оружейный список не входит.

[Проверки диалога Коряги](../tests/run_snag_nimble_dialog_tests.lua) загружают реальные SGM-условия и обе реализации диалога под LuaJIT. Они проверяют исходные модели в слотах 2/3 и рюкзаке, текущие STCOP-модели, передачу оружия, исключение обычного оружия/брони и отсутствие повторной передачи секций при ограблении. Игровая проверка остаётся отдельной: полный перезапуск, прежнее сохранение с F2000 Nimble, разговор с Корягой и проверка выбранного ответа. Новые callback, storage и startup-регистрации не добавляются.

## Обязательная матрица регрессии

| Сценарий | Ожидаемый инвариант |
|---|---|
| Только SGM | Нет STCOP maps/items/rewards/dialog actions в активном стеке |
| Extension до service | Queue принята после публикации |
| Service до extension | Immediate API call применяет те же данные |
| Повторный start/регистрация | Нет дублей books/catalogue/callback effects |
| Ready/info до actor | Обработка безопасно отложена |
| Условие уже выполнено при load | Невыданная награда разрешается после готовности |
| Книга уже в инвентаре/прочитана | once-info фиксируется без второго предмета |
| Провал Military или бегство цели B35 | Награда успеха не выдаётся |
| Кодовый тайник и fallback first take | Один и тот же open-info, отсутствие двойной выдачи |
| Scoped weapon у телохранителя | Включение по effective parent_section, исключение quest item |
| XML заказ | Корректный item, ранг, проверка денег, оплата и дальнейшая выдача |

LuaJIT `loadfile` проверяет синтаксис; stub-тесты проверяют API/порядок, но не движковые userdata или сохранение. Полный перезапуск, новая игра для новых upgrade trees, save/load и игровой сценарий выполняются человеком. Состояние `verified-static` не заявляет, что эти gameplay-сценарии уже пройдены.
