---
doc_id: stcop.arsenal-loadouts
title: "Арсенал STCOP, профили оружия и доступность в мире"
kind: reference
status: verified-static
updated: 2026-12-26
topics: [arsenal, weapons, profiles, hit_probability_gd, rpm, parent_section, loadout, spawn_supplies, trade, ammo, HUD]
sources: [../configs/weapons/stcop_content.ltx, ../configs/weapons/stcop_patches.ltx, ../configs/weapons/AR/w_ak12.ltx, ../../ixray-sgm/configs/mod_defines_50_sgm_weapon.ltx, ../configs/mod_engine_external_stcop_loadout.ltx, ../configs/gameplay/mod_character_desc_general_stcop_loadouts.xml, ../configs/gameplay/loadouts/stalker/tier_1.ltx, ../configs/prefetch/mod_prefetch_globals_stwpbase.ltx, ../configs/weapons/stcop/patches/weapons/p_rpg7.ltx, ../configs/misc/mod_death_generic_50_stcop_ammo.ltx, ../configs/misc/mod_death_items_count_50_stcop_ammo.ltx, ../configs/misc/trade/order_traders/mod_default_sections_stcop_trade.ltx, ../configs/misc/trade/order_traders/mod_default_sections_stcop_weapon_buy_block.ltx, ../textures/ui/ui_icon_equipment_stcopwp.dds, ../textures/wpn/wpn_m60.dds, ../textures/wpn/wpn_vssk_body_bump.dds, ../../ixray-sgm/configs/weapons/common/bullet_speed_profiles.ltx, ../configs/weapons/stcop/patches/weapons/p_deagle.ltx]
---

# Арсенал STCOP, профили оружия и доступность в мире

Арсенал состоит из собственных weapon definitions и изменений оружия SGM. Расположение файла в `AR` или `P` не доказывает, что все его секции — независимые предметы: там могут быть HUD, scoped-варианты, sound/profile parents. Исчерпывающий активный список определяется include closure [stcop_content.ltx](../configs/weapons/stcop_content.ltx) и [stcop_patches.ltx](../configs/weapons/stcop_patches.ltx).

## Файлы и section IDs

| Семейство | Каталог | Характерные соответствия |
|---|---|---|
| Автоматы/винтовки | [weapons/AR](../configs/weapons/AR) | `w_ak12.ltx → wpn_ak12`; `w_lr300ml.ltx` не означает weapon ID `wpn_lr300ml` |
| Пистолеты | [weapons/P](../configs/weapons/P) | `w_fiveseven.ltx → wpn_fn57`; `w_tt33.ltx → wpn_tt33` |
| Дробовики | [weapons/SHTG](../configs/weapons/SHTG) | `wpn_saiga`, `wpn_vepr`, `wpn_fort500` |
| Пистолеты-пулемёты | [weapons/SMG](../configs/weapons/SMG) | `wpn_kriss_vector`, `wpn_kedr`, `wpn_p90` |
| Снайперские винтовки | [weapons/SR](../configs/weapons/SR) | `w_l96a1.ltx → wpn_l96`; `wpn_sr25`, `wpn_vssk` |
| Пулемёты | [weapons/LMG](../configs/weapons/LMG) | `w_hk21e.ltx → wpn_hk21`; `wpn_pkp`, `wpn_m60` |
| Уникальные варианты | [stcop/unique_content.ltx](../configs/weapons/stcop/unique_content.ltx), [unique_patches.ltx](../configs/weapons/stcop/unique_patches.ltx) | Definitions и изменения загружаются последними в своих списках |
| Общие parents | [stcop/common](../configs/weapons/stcop/common) | Defaults, sounds, projectiles |
| Обвесы | [stcop/addons](../configs/weapons/stcop/addons) | Scopes, silencers, launchers |
| Патроны | [stcop/ammo](../configs/weapons/stcop/ammo) | Только собственные definitions |
| Изменения SGM | [stcop/patches](../configs/weapons/stcop/patches) | Common, ammo, weapons, upgrades |

Поиск новой модели всегда проверяет literal section header. Нельзя вычислять `skill_book`, `parent_section`, upgrade IDs или loot key заменой префикса физического имени файла.

## Разбор `wpn_ak12`

В [w_ak12.ltx](../configs/weapons/AR/w_ak12.ltx) оружие наследует:

`weapon_probability_rpm_600_700, stcop_default_weapon_params, wpn_ak12_sounds, mod_stcop_ak12, mod_stcop_ak12_damage, cost_stcop_ak12`.

Отдельные профили задают стоимость, skill book (`increasing_skill_info = skill_book_ak12`), weapon type и damage. В weapon section находятся engine class `WP_AK74`, `parent_section = wpn_ak12`, доступ к mechanic через `sgm_upgrade_mechanic = wpn_ak74`, собственные группы `stcop_ak12_*`, HUD и модель.

`ammo_class` использует SGM `ammo_5.45x39_fmj` и `ammo_5.45x39_ap`; это общие секции SGM, а не отдельная копия STCOP. Иконки ссылаются на `ui/ui_icon_equipment_stcopwp` и `ui/ui_actor_weapons_stcopwp`. Этот пример показывает взаимосвязи; актуальные числовые параметры читать из рабочего файла и effective parents.

[stcop_default_weapon_params](../configs/weapons/stcop/common/defaults.ltx) наследует `default_weapon_params`, задаёт общие STCOP значения, включая `ammo_in_chamber` и `block_firemode_glm`. Tracers и suppressor smoke наследуются из SGM. Не копировать эти поля в модели без обоснованной разницы.

Иконки канистр, газового баллона, бочек и ящика с динамитом берутся из
общего атласа SGM. [Эксплозивные объекты STCOP](../configs/weapons/stcop/patches/common/p_explosives.ltx)
задают свои координаты в 100-пиксельной сетке. Ячейки содержат рендеры
соответствующих игровых моделей и сохраняют размеры сетки инвентаря.

## Скорость пули и глушители

Оружие STCOP наследует числовые `bullet_speed` и `silencer_bullet_speed`
из [профилей SGM](../../ixray-sgm/configs/weapons/common/bullet_speed_profiles.ltx).
Собственные модели выбирают профиль в секции параметров стрельбы. Общие
модели получают его из оружия SGM, а Desert Eagle под .50 AE выбирает профиль
этого калибра в [патче оружия](../configs/weapons/stcop/patches/weapons/p_deagle.ltx).
У `wpn_ak12` и `wpn_ak74m` тот же профиль начальной скорости, что и у АК-74 SGM.

Съёмные глушители наследуют `bullet_speed_k = 1.0` из SGM. Значение
`silencer_bullet_speed` используется в карточке оружия, а скорость выстрела
съёмный глушитель меняет через `bullet_speed_k`. Прибавки скорости в деревьях
улучшений задаются отдельно.

## Оружие за спиной у NPC

В паре с поддерживающей сборкой IX-Ray STCOP включает параметр
[HideNpcBackWeapons](../configs/mod_engine_external_stwpbase.ltx) в секции
`[gameplay]` файла `engine_external.ltx`. Движок пропускает отрисовку мировой
модели, пока оружие закреплено за спиной у сталкера. Модель видна в руках и на
земле. Положение оружия, анимации и экипировка обновляются штатно. По умолчанию
без патча STCOP используется `false`. Значение читается один раз за запуск.

После полного перезапуска проверить на одном NPC с длинноствольным оружием
переходы «в руках → за спиной → в руках» и модель выпавшего оружия. Прирост
производительности проверяется отдельно в одинаковой сцене с обоими значениями
параметра.

## Точность NPC и темп автоматического огня

Общие RPM-профили `weapon_probability_rpm_*` принадлежат SGM и определены в
[mod_defines_50_sgm_weapon.ltx](../../ixray-sgm/configs/mod_defines_50_sgm_weapon.ltx).
Собственные автоматические секции STCOP выбирают их через обычное наследование;
прицельные и другие варианты наследуют профиль корневой модели. Критерий,
границы диапазонов и четыре эффективных `hit_probability_gd_*` описаны в
[документации оружия SGM](../../ixray-sgm/.ai/configuration/weapons-and-ammunition.md#npc-accuracy-profiles-by-automatic-weapon-rpm).

Классификация использует базовые `rpm` и `fire_modes` секции без применённых
улучшений. Точные 600, 700 и 800 RPM относятся к следующему диапазону. Для
800 RPM и выше используется максимальное уменьшение `-0.15`, включая
`wpn_famas` с 950 RPM и `wpn_kriss_vector` с 1000 RPM. STCOP не копирует
числовые значения профилей и автоматически получает изменение общей базы SGM.

## Новые патроны и общие калибры

STCOP content явно включает дополнительные ammo files для 12.7×55, .338 Lapua, .357, 5.7×28, .50 AE, .50 BMG, 7.62×25, 7.62×39, 7.62×51, 7.62×54, 7.92×57, 9×39 и VOG-25. Наличие файла калибра не означает, что весь калибр переопределяет SGM: проверять конкретные section IDs.

Common SGM calibre balance остаётся у SGM. В [stcop_patches.ltx](../configs/weapons/stcop_patches.ltx) сохранены только подключённые непустые intentional ammo deltas: `p_12x76`, `p_7_62x54`, `p_base`, `p_gauss`, `p_og_7b`, `p_vog_25`, `p_sgm_extensions`. Новое отличие требует самостоятельного обоснования.

[patches/ammo/p_sgm_extensions.ltx](../configs/weapons/stcop/patches/ammo/p_sgm_extensions.ltx) расширяет Lua ammo membership. Дополнительные loot-интеграции отделены: [mod_death_items_count_50_stcop_ammo.ltx](../configs/misc/mod_death_items_count_50_stcop_ammo.ltx) и [mod_ph_box_items_by_levels_50_stcop_ammo.ltx](../configs/misc/mod_ph_box_items_by_levels_50_stcop_ammo.ltx). Расширение одного списка не заменяет эти механизмы.

[Патч посмертного лута](../configs/misc/mod_death_generic_50_stcop_ammo.ltx) дополняет зависимости общих патронов точными секциями оружия STCOP. Зависимости используют полные ID, включая варианты прицелов с дефисом в имени секции. Кандидаты на выпадение добавляются в общий список stalker, от которого наследуют таблицы боевых группировок, включая «Альфу». Менеджер проверяет наличие совместимого оружия у NPC. Диапазоны сложности задают число отдельных патронов. Для шести бронебойных, специальных и подствольных боеприпасов секция `stcop_corpse_ammo_chance` задаёт 1% на каждый подходящий тип боеприпаса на трупе. Для ВОГ-25П патч STCOP включает правило [item_dependence_requires_launcher], которое проверяет подствольник на совместимом оружии. При успехе выдаётся число патронов из штатного диапазона сложности. Для патронов без совместимого оружия записаны только диапазоны количества. Статическая проверка сверяет зависимости с итоговыми ammo_class и grenade_class, а список кандидатов с каждой секцией item_count в обоих стеках. Выдачу после смерти бойца нужно отдельно проверить в игре.

## Как NPC получает оружие

[mod_engine_external_stcop_loadout.ltx](../configs/mod_engine_external_stcop_loadout.ltx) меняет `[spawn_supplies]`:

~~~ini
EnableLoadoutsSupplies = true
EnableSpawnFullRandomLoadout = false
EnableSpawnOnceRandomItemPerEachLoadouts = true
EnableSpawnOnceRandomitemByRandomLoadout = false
~~~

В данных используются группы `[spawn_loadout]`, `[spawn_loadout2]` и другие, встроенные в XML supplies. Литералы `\n` в LTX-фрагментах являются частью текста для XML/INI supplies; их нельзя механически заменить обычными переводами строк.

Пример [loadouts/stalker/tier_1.ltx](../configs/gameplay/loadouts/stalker/tier_1.ltx) разделяет основное оружие и пистолеты на две группы. Он не является одной общей таблицей вероятностей всего NPC. Точное поведение выбора определяется включёнными engine flags и их реализацией; значения `= 1` нельзя без проверки reader интерпретировать как полный шанс конкретного предмета.

[mod_character_desc_general_stcop_loadouts.xml](../configs/gameplay/mod_character_desc_general_stcop_loadouts.xml) заменяет supplies обычных simulation profiles, например `sim_default_duty_0_default_0`. Вместе с weapon-loadout он сохраняет подключения обычных предметов, еды, лекарств и при необходимости гранат. Actor и именованные квестовые NPC намеренно исключены этим override.

Во всех 200 supplies-блоках этого XMLOverride сначала расположен `[spawn]`
с обычными предметами и вероятностными гранатами, а оружейный loadout
подключён последним. Директивы остаются в первом столбце. Перестановка
сохраняет точные секции и значения после раскрытия include; отдельная
группа гранат снайпера внутри его loadout сохранена.

Лодауты NPC в SGM и STCOP выдают оружие без съёмных прицелов. Штатная оптика
задаётся секцией оружия. Тип патронов, глушители и подствольники задаются
прежними параметрами лодаутов.

Секция `[prefetch_visuals_weapons]` в списке предзагрузки STCOP содержит
мировые модели из параметра `visual`. Модели от первого лица, отдельные прицелы
и модели оружия с установленными съёмными прицелами загружаются по запросу.
[Список предзагрузки STCOP](../configs/prefetch/mod_prefetch_globals_stwpbase.ltx)

## Единое дерево loadout datasets

| Путь | Потребитель/разделение |
|---|---|
| `gameplay/loadouts/<community>/tier_*.ltx` | Generic simulation profiles |
| `gameplay/loadouts/military/sniper.ltx`, `monolith/sniper.ltx` | Специализированные наборы |
| `gameplay/loadouts/escape_*.ltx`, `marsh_*.ltx`, `military_ak.ltx` | Конкретные ранние/локационные профили |
| `gameplay/loadouts/respawn/<community>/tier_*.ltx` | SGM respawn profiles |
| `gameplay/loadouts/freeplay_zombied/tier_*.ltx` | Freeplay zombied |
| `gameplay/loadouts/alfa_force/<role>/tier_*.ltx` | Alfa commander, shotgunner, sniper, specnaz |

В стандартных путях используется `duty`, а в respawn — `dolg`; это реальные имена каталогов, не опечатка для массового переименования. Все наборы хранятся под `gameplay/loadouts`, но разделение потребителей сохраняют подкаталоги. Часть consumers лежит в SGM: например [character_desc_extended.xml](../../ixray-sgm/configs/gameplay/character_desc_extended.xml) включает freeplay loadouts. Один и тот же virtual path STCOP может заменять базовый dataset без изменения XML consumer.

Нельзя добавлять всё оружие сразу во все tiers ради «полной интеграции». Tier и роль — часть баланса доступности. После изменения проверить конкретный consumer, наличие каждой weapon section и отсутствие загрязнения набора без STCOP.

Кордонские `escape_pistol.ltx`, `escape_smg.ltx` и `escape_shotgun.ltx`
содержат только оружейные секции. В `character_desc_escape.xml` обычные
предметы и гранаты находятся в единственном `[spawn]`, а оружейный include
стоит последним. Еда из прежнего начала loadout перенесена в supplies с
сохранением итоговых значений. Повторных `[spawn]` и `![spawn]` здесь нет.

XML-директивы `#include` в `mod_character_desc_general_stcop_loadouts.xml`
должны начинаться с первого столбца строки. XML-парсер активной ветки
`default-dev` не удаляет отступы перед проверкой директивы. Форматирование
с отступами оставляет include текстом вместо подключения набора. Проверять
нужно развёрнутый XML по правилам целевого движка, затем `[spawn]` и loadout;
присутствия предмета в исходном include недостаточно.

## Торговля, заказы и rewards

[configs/misc/trade](../configs/misc/trade) содержит полные trade resources и DLTX patches. [order_traders](../configs/misc/trade/order_traders) расширяет таблицы SGM. Патчи `*_stcop_tier5_order_only.ltx` удаляют отдельные сильные модели из обычных supplies; dialogue XML и `sgm_stcop_trader_orders` связывают их с заказом.

[mod_default_sections_stcop_trade.ltx](../configs/misc/trade/order_traders/mod_default_sections_stcop_trade.ltx)
сохраняет интеграцию оружия STCOP в ассортимент и остальные торговые таблицы.
Отдельный автоматический
[mod_default_sections_stcop_weapon_buy_block.ltx](../configs/misc/trade/order_traders/mod_default_sections_stcop_weapon_buy_block.ltx)
лексикографически загружается после него и задаёт пустые значения всех 71
оружейных ключей в `default_order_trader_buy`,
`default_order_trader_buy_upgraded` и
`default_order_trader_buy_upgraded_hidden`. Поэтому заказные торговцы SGM не
покупают у актёра оружие STCOP. Патроны, обвесы и продажа оружия актёру этим
патчем не изменяются.

Таким образом weapon definition, продажа, NPC loadout, труп/ящик, заказ и skill-book reward — независимые каналы. Для нового предмета явно выбрать нужные каналы и проверить их владельцев. [Runtime-интеграция](runtime-integration.md) описывает точные script API и флаги.

## HUD и улучшения

[mod_engine_external_stwpbase.ltx](../configs/mod_engine_external_stwpbase.ltx) включает `EnableWeaponInertion` и `EnableWeaponCollision`; `EnableDelayedWeaponActions` в текущем файле выключен (`false`). HUD definitions находятся в [mod_defines_50_stcop_weapon_hud.ltx](../configs/mod_defines_50_stcop_weapon_hud.ltx); позднее исключение ограничено двумя forward position fields в [mod_system_stcop_hud.ltx](../configs/mod_system_stcop_hud.ltx).

[mod_engine_external_stcop_hud.ltx](../configs/mod_engine_external_stcop_hud.ltx)
задаёт HudViewportNear = 0.05 в секции [render] для моделей STCOP. Без STCOP
действует значение SGM 0.2. Индивидуальные секции HUD могут задавать свой
hud_viewport_near.

Оружие с деревом SGM использует его исходные группы, свойства и иконки. У 67 самостоятельных моделей STCOP есть собственные группы и узлы на основе донора SGM. Прицельные варианты наследуют дерево модели. Требования механика задают `sgm_upgrade_mechanic` и `sgm_upgrade_requirements`. Оба INI подключают [деревья STCOP](../configs/weapons/stcop/upgrades/families) через `stcop_upgrades.ltx`. [Модели, доноры и совместимость сохранений](../docs/weapon-upgrade-balance.md) и [порядок загрузки](../../ixray-sgm/.ai/configuration/upgrades.md).

## РПГ-7: готовность после перезарядки

[Существующий патч РПГ](../configs/weapons/stcop/patches/weapons/p_rpg7.ltx) задаёт
`rpm = 12` только для STCOP. Без STCOP оружие наследует `rpm = 6` из
`mod_rpg7_damage` в [базовом файле SGM](../../ixray-sgm/configs/weapons/weapons/w_rpg7.ltx).

В движке `rel1.4-new` (`0fe174971`) интервал между выстрелами равен `60 / rpm`.
Счётчик уменьшается при перезарядке, но её завершение не сбрасывает остаток.
STCOP использует `rpg7_iwp_reload` / `reload`: в обоих OMF записан 141 кадр
при 30 кадрах/с и скорости 1, то есть около 4,7 секунды. Старый интервал
10 секунд мог сохранять запрет выстрела после завершения этой анимации.
Выбранный интервал 5 секунд близок к длительности перезарядки и сохраняет
более строгий предел темпа стрельбы, чем `rpm = 60`. При начале перезарядки
сразу после выстрела после её завершения может оставаться около 0,3 секунды.
Время до начала перезарядки уменьшает этот остаток. Сама перезарядка,
боезапас и проверка занятости оружия продолжают ограничивать следующий выстрел.
Настройка относится ко всем экземплярам `wpn_rpg7`, включая оружие NPC.

Статически проверять подключение существующего патча, наследование в SGM
и SGM + STCOP, а также оба варианта анимации перезарядки. Игровая приёмка
остаётся отдельной: после полного перезапуска проверить повторный выстрел
сразу после перезарядки, с прицеливанием и без него, обычный и улучшенный РПГ.

## Проверка арсенала

Для каждого изменённого weapon ID статически проверить: владелец, родители, effective fields, ammo, HUD/resources, localized strings, upgrade closure, variants и каждый затронутый канал выдачи. Для общего калибра проверить прохождение SGM base change в STCOP без второй правки.

Человек проверяет representative pistol/SMG/rifle/shotgun/sniper/LMG, scoped-вариант, глушитель/подствольник, chamber/reload, collision/inertion, работу механика и конкретный изменённый loadout/trader. Отсутствие ошибок parser не доказывает исправность motion или экономического сценария.

RAG namespaces: `ixray-sgm-stcop` для source; `ixray-sgm-stcop-docs` для этой страницы. Искомые якоря: `parent_section`, `stcop_content`, `spawn_loadout`, `EnableSpawnOnceRandomItemPerEachLoadouts`, `sgm_ammo_extensions`.


## HQ-иконки патронов и upscale существующего атласа

Существующий `textures/ui/ui_icon_equipment_stcopwp.dds` имеет размер 4096×4096 и один mip-уровень. С 2026-11-19 он сжат в BC7_UNORM (DXGI 98) через NVIDIA Texture Tools Exporter 2024.1.1 с качеством highest; разрешение, расположение иконок и straight alpha сохранены. Прежние иконки сохраняют координаты сетки и экранные слоты, получая удвоенную физическую сетку через inv_scale=2.0 из общей базы SGM. 18 HQ-областей STCOP, включая отдельный вариант ОГ-7В, перенесены в свободные области увеличенного атласа без ресемплинга. В `stcop/ammo/a_*.ltx` записаны путь этого атласа, inv_scale=2.0 и координаты новых ячеек; ОГ-7В настроен в существующем `stcop/patches/ammo/p_og_7b.ltx`. Отдельные `mod_system_stcop_ammo_hq.ltx` и `ui_icon_ammo_stcop_hq.dds` удалены. Общие патроны получают свой ресурс из SGM. Подробности, потребители масштаба и границы проверки — в [ресурсах SGM](../../ixray-sgm/.ai/configuration/resources-and-localization.md).

## Иконки установленного обвеса АК-74

В проверенной ветке движка `rel1.4-new` (`0fe174971`),
`CUIWeaponCellItem::CreateIcon` и `CreateDragItem` выбирают `icons_texture`
оружия, а `InitAddon` берёт прямоугольник и масштаб из секции обвеса.
Поэтому оружие и его установленный глушитель, прицел или подствольник должны
иметь совместимые области в одном атласе. Отдельная текстура только с оружием
не удовлетворяет этому условию, даже если отдельный предмет обвеса отображается.

[Патч АК-74](../configs/weapons/stcop/patches/weapons/p_ak74.ltx) использует
`ui/ui_icon_equipment_stcopwp`, `inv_grid_x = 25`, `inv_grid_y = 12`.
При сохранённых размере 5×2 клетки и `inv_scale = 2` это прямоугольник
(2500, 1200, 500, 200) в пикселях DDS. В него точно скопирована очищенная
иконка из `ui_icon_ak74_stcop.dds`; прежнее пересечение с ОГ-7В не используется.
Другие области общего атласа и параметры обвесов не меняются. Варианты АК-74
наследуют эти настройки. Отдельный DDS сохранён как исходник копирования.

При дальнейших переносах проверять include-цепочку, наследуемые варианты,
занятость атласа и реальные пиксели обвесов. Статическая проверка для SGM и
SGM + STCOP не заменяет проверку человеком после полного перезапуска:
АК-74 с ТГП-А в рюкзаке, оружейном слоте и при перетаскивании; отдельно прицел
и подствольник. Поведение другой версии движка нужно сверять с её исходниками.

## Иконки четырёх детекторов STCOP

«Отклик», «Медведь», «Велес» и «Сварог» используют рендеры из собственных
world-моделей и текстур STCOP. Они заменяют существующие ячейки в
[ui_icon_equipment_stcopwp.dds](../textures/ui/ui_icon_equipment_stcopwp.dds):
соответственно `(900,1400,100,100)`, `(1500,700,100,100)`,
`(500,1400,100,100)` и `(1900,2100,100,100)`, в пикселях DDS.
Размер инвентаря 1×1 и `inv_scale=2` сохраняются. Базовые координаты задают
[devices.ltx](../configs/misc/devices.ltx) и существующий
[корневой патч совместимости](../configs/mod_system_stcop_icon_atlases.ltx).
Ячейка «Велеса» также используется `mp_detector_advanced`.

Четыре секции `detector_*_up` наследуют иконку соответствующего базового
детектора, а `ui_upgrade_arrow2` подключается отдельно через `item_custom_mark`
из [SGM upgrades](../../ixray-sgm/configs/misc/items/sgm_upgrades.ltx).
Устаревший автоматический патч `mod_sgm_upgrades_stcop_icon_atlases.ltx`
удалён: его координаты попадали в занятые оружием области атласа.
Эти пиксели не очищаются и не перезаписываются. «Омега», «Серафим», остальные
иконки, конфиги базового SGM, исходные модели и текстуры моделей сохраняются.

Статическая проверка включает effective values и include closure отдельно
для SGM и SGM+STCOP, совпадение установленных ячеек с PNG, независимое DDS
декодирование и сохранность всех байтов вне четырёх областей. Предусмотрен
точечный откат с проверкой текущих ячеек и восстановлением удалённого патча.
Вид обычных и улучшенных детекторов проверяет пользователь после полного
перезапуска игры с STCOP; статические проверки не заменяют игровую приёмку.

## Сжатие DDS первого прохода (2026-11-19)

NVIDIA Texture Tools Exporter 2024.1.1 перевёл три несжатых ресурса STCOP в
BC7_UNORM (DXGI 98), quality highest, без изменения разрешения и виртуальных путей:

- `textures/ui/ui_icon_equipment_stcopwp.dds`: 4096×4096, один уровень,
  67108992 → 16777364 байта; straight alpha, координаты ячеек сохранены.
- `textures/wpn/wpn_m60.dds`: 4096×4096, новая полная цепочка из 13 mip-уровней,
  Kaiser-фильтр с gamma-correct downsampling; 67108992 → 22369796 байт.
- `textures/wpn/wpn_vssk_body_bump.dds`: 2048×2048, сохранены исходные 12
  mip-уровней без регенерации; 22369748 → 5592580 байт. Все четыре канала
  остаются данными исходной bump-карты, без перестановки, нормализации или
  применения premultiplied alpha.

Резервные копии, команды экспорта, SHA-256 и восстановление находятся в
`outputs/dds-bc7-first-pass-20261119-185345/` корня установленной игры.
Сжатие BC7 с потерями: декодирование и сравнение каналов не заменяют проверку
иконок, M60 и ВССК человеком в игре. Ускорение загрузки пока не измерено;
для сравнения нужен полный перезапуск и повтор того же эпизода в Tracy.
