# PF1e Party Folder

## Changes in version 2.2.19

- Preserve each viewer's own inventory and sidebar scroll positions when the stash refreshes after a deletion.

## Changes in version 2.2.18

- Match the size and top-centered crop of circular stash portraits in the coin distribution dialog.

## Changes in version 2.2.17

- Open the coin distribution dialog at 500 by 380 pixels with a native resize handle. Scroll the recipients independently and keep the chosen size when switching modes.

## Changes in version 2.2.16

- Split coins between all eligible members or a selection of portraits, keeping remainders in the stash.
- Post public PF1 item cards by clicking stash icons, including items in containers.
- Handle Item Piles vault drops directly. Verify the destination stack before requesting removal through Item Piles.

## Changes in version 2.2.15

- Collapse Overview attack groups by default. Each heading shows a disclosure arrow and the attack count, and keeps its open state when the party sheet rerenders.

## Changes in version 2.2.14

- Tighten Overview attack rows and use saving-throw-style labels with distinct icons above each value.

## Changes in version 2.2.13

- Present Overview attacks as a readable list with larger icons and names. Each attack uses the same stat badges as the combat checks above it and only shows applicable parameters.

## Changes in version 2.2.12

- Show each member's Combat attacks below their Overview skills, using PF1's attack, damage and range calculations. Owners and the GM can use an attack directly.
- Correct the gallery names and search terms for 17 banner symbols across all colors.

## Changes in version 2.2.11

- Merge indexed partial item-sheet updates into existing PF1 arrays before saving temporary stash documents, preserving change targets, IDs and fields not submitted by the form.
- Keep explicit array replacements and deletions intact; apply the same behavior to nested item sheets and other PF1 array fields.

## Changes in version 2.2.10

- Preserve PF1's structured per-item weight when opening stash item sheets, including container contents and legacy numeric weights.
- Read per-item weight from weight.value rather than derived stack/container totals, avoiding multiplication of quantity twice.

## Changes in version 2.2.9

- Add an opt-in per-party observer view for members with limited or no native actor access across Overview, Statistics and Stash.
- Preserve native actor ownership and explicit party privacy settings; promoted viewers cannot edit statistics, adjust hero points, remove members or roll individual checks for those actors.

## Changes in version 2.2.8

- Send failed curse identification notices through the active GM as blind GM-only messages, excluding the rolling player.
- Use the unidentified description for unidentified stash items without falling back to their hidden identified text.
- Enrich expanded stash descriptions with Foundry's native content links and player-aware secret filtering.

## Changes in version 2.2.7

- Reduce charge input width to 28px and align the compact charge block next to the price column, reclaiming name space.
- Synchronize images on the open temporary item document before rendering after edits, so identification changes update immediately for both stash items and container contents.

## Changes in version 2.2.6

- Make party settings resizable and scrollable while keeping action buttons visible.
- Enlarge charge inputs with symmetric current/max spacing; items without charges reclaim the charge column for their names.
- Add edit, split, transfer and delete controls to container contents alongside identification. Changes target the contained item and preserve the container and its other contents.

## Changes in version 2.2.5

- Align stash headers, item rows and container contents on one shared column layout; charges sit immediately before price without a heading.
- Tighten spacing around the current/max charge separator.
- Add an enabled-by-default per-party option for unidentified icon replacement. Disabling it displays original icons in the stash and identification tables without changing stored images or actor inventory behavior; Ru Improvements' global toggle remains respected.

## Changes in version 2.2.4

- Unidentified stash items use their unidentified price; editing it preserves the identified price and price per charge.
- Show and edit remaining charges in stash rows and container contents. Recalculate values using PF1's base price plus remaining-charge value and broken-item adjustment.
- Restore original image data at actor-transfer boundaries so Ru Improvements preserves the correct icon during creation and later identification.
- Correct the fourteen requested creature labels and search terms across all token colors without renaming image files.

## Changes in version 2.2.3

- Participant names use the prototype token name, including existing snapshot views, skill tooltips and member selection menus; blank token names fall back to the actor name.
- Skill, language and statistic tooltip backgrounds grow with their content up to the viewport width.
- Long names and source descriptions wrap within the background; skill bonuses retain their own aligned column.

## Changes in version 2.2.2

- Center and enlarge the hidden-data notice with a serif font and theme-aware text color.
- Shift skill checks use PF1's native roll with a separately labeled Hero Point +8 term, preserving all sources, dice, context notes and chat visibility.
- Do not spend a hero point when PF1 cancels or cannot prepare the roll; mark the resulting message to prevent a second hero-point bonus.

## Changes in version 2.2.1

- Player-assigned characters have full party visibility without granting editing rights; party visibility and privacy controls still apply.
- Limited members show their portrait, HP and a hidden-data notice. Their languages, skills and knowledge checks appear in the standard Overview categories.
- Party totals exclude hidden monetary values independently for currency and property. GM and owner views retain their available values.
- Changing a player's assigned character refreshes open party menus.

## Changes in version 2.2.0

- Configure folder visibility per player, including offline players, without changing actor ownership.
- In All, hidden folders conceal actors with no native access. Visible folders provide a Limited fallback; native Limited, Observer and Owner permissions remain authoritative.
- Limited viewers see identity, known languages and strong skill names, without statistics, numeric bonuses or wealth. Observers see full details; Owners can edit statistics regardless of read-only party roll settings.
- Separate property (item value plus currency) from wealth (currency only). Legacy currency/property privacy choices are read compatibly, and party-total privacy remains independent.
- Hidden folder inheritance applies to folder buttons; it does not revoke explicit actor permissions in All.

## Changes in version 2.1.1

- Replace the header version line with Composition and Groups, restoring the compact three-line header.
- Add separate per-member currency and wealth privacy checkboxes; owners and GMs retain visibility, and aggregate privacy remains independent.
- Add subfolder visibility controls inside Composition and Groups: visible, owners only, or hidden from players. Restrictions apply to descendants and all views, including the All group and virtual display assignments.

## Changes in version 2.1.0

- Include characters and NPC companions from nested party folders, stopping at other party roots.
- Configure each participant's Overview, Statistics and Stash visibility and virtual display group in Module Settings > Party Composition and Groups.
- Optionally switch folder groups in the party menu. Members can appear in every group without moving their actor documents.
- Hide individual participants from other players in the visibility/language settings; their owners and GMs retain visibility.
- Add independent party-menu settings for hiding other characters' wealth and hiding party wealth totals. Shared stash amounts remain visible.
- Filter language and skill summaries, group rolls, token drops, rest and stash recipients to the relevant displayed group.

Display and privacy options affect the party menu, not Foundry document ownership. Disabling the party-total privacy option shows the sum of values visible to the viewer, excluding hidden amounts.

## Changes in version 2.0.9

- Update hero-point controls without resetting scroll positions or rebuilding party statistics.
- Read current hero points from synchronized party flags when reopening a menu that uses cached public statistics.

## Changes in version 2.0.8

- Honor Ru Improvements' unidentified-image setting in the stash, including nested items and live setting changes.
- Use PF1 spell conversion and include remaining charges in wand prices without changing the base price when opening a sheet.
- Hide the quick-roll summary by default, with a party-menu setting to restore it; individual actor rolls are unchanged.
- Drag Overview portraits to the canvas or drag the Quick Rolls party handle to place all permitted members using their prototype tokens.
- Center the party image-picker icon inside its circular button.

## Changes in version 2.0.4

- Replaced Foundry's stretched global statistic tooltip with the native PF1 actor-sheet tooltip markup and positioning.
- Restored PF1 source-row alignment and native inline-roll colors for situational notes.
- Kept the complete formula, source, modifier, and context-note data added in version 2.0.3.

## Changes in version 2.0.3

- Rebuilt statistic tooltips from the same formula rows, source groups, modifier types, and contextual notes used by PF1 actor sheets.
- Added the omitted armor, shield, general attack, ability, size, CMD, and AC context details to their respective tooltips.
- Restored the native PF1 three-column tooltip layout and constrained long notes to remain inside the translucent panel.

## Changes in version 2.0.2

- Expanded statistic tooltips and applied the translucent black PF1 actor-sheet presentation without text escaping their bounds.
- Replaced the Stealth icon with a hooded rogue-style head.
- Kept all ability names at the same size and enlarged combat-check cards instead of shrinking their labels.

## Changes in version 2.0.1

- Matched statistic source tooltips to the compact three-column layout used by native PF1 actor sheets.
- Replaced the Stealth quick-roll icon with footprints.
- Kept combat-check labels readable when the party window is narrowed and prevented Constitution from splitting its final letter.

## Changes in version 2.0.0

- Added a visible persistent switch between public and GM-only party quick rolls.
- Restyled quick-roll checks to match the compact PF2e RU skill typography and replaced the Stealth icon.
- Highlighted social defenses and rebuilt statistic tooltips in the native PF1 source-breakdown style.

## Changes in version 1.9.9

- Synchronized stash identification and unidentified display names across all connected clients and open identification tables.
- Replaced static identification formulas with PF1 native Spellcraft checks, one complete actor-sheet roll per item.
- Added party-wide quick rolls for five skills and all three saving throws, with public or GM-only summaries and a rounded-down average.
- Added Demoralize and Feint defenses to statistics with source and situational-bonus tooltips.

## Changes in version 1.9.8

- Replaced decorative corner marks with the same subtle inset and outer edge used by stash category bars.
- Immediately refreshes the public party snapshot and every open party sheet when a member actor is deleted.

## Changes in version 1.9.7

- Added NPC actors as supported party-folder members and statistics entries.
- Displayed PF1 unidentified item names throughout the stash, including nested container contents.
- Matched actor wealth to PF1's native item valuation, including containers, charges, quantities, broken items, and unidentified prices.
- Added inner corner accents to statistics, identification, and total-weight bars, and applied circular portraits to statistics in circular portrait mode.

## Changes in version 1.9.6

- Added party-menu settings for hiding identification DCs, limiting identification to the user's assigned character, and limiting party-statistic rolls to owned actors.
- Added a module-settings manager for creating independent additional party menus with separate folders, members, stashes, hero points, and metagame settings.
- Extended public snapshots, folder controls, actor hooks, and hero-point integration to support multiple party menus without changing the existing primary party.

## Changes in version 1.9.5

- Removed deprecated Foundry `Document.data` reads when opening stash items and containers.
- Kept other members' statistics private while exposing their visible or substituted party languages.
- Allowed every player to open and use party-stash item identification, with GM-authoritative automatic updates.
- Added optional Ru Improvements curse-identification rules and unidentified-icon synchronization.

## Changes in version 1.9.4

- Made container expansion arrows black in the dark theme.
- Isolated and centered current/maximum HP inputs from generic dark-theme input sizing.

## Changes in version 1.9.3

- Replaced teal ability, speed, maneuverability, and size labels with the shared interface blue palette.

## Changes in version 1.9.2

- Darkened the graphite fill used for negative HP while keeping it distinct from pure black.

## Changes in version 1.9.1

- Added graphite heart filling for negative HP, proportional to the negative value.
- Tightened current and maximum HP values around the separator.
- Unified the numeric size of current, maximum, temporary, and nonlethal HP values.

## Changes in version 1.9.0

- Smoothed the custom heart and drop shapes and introduced a more distinctive curved shield.
- Tightened current and maximum HP values around their separator.
- Reduced saving throw totals to sit just below AC values in visual weight.

## Changes in version 1.8.9

- Rebuilt HP indicators as custom outlined angular shapes with evenly spaced labels above them.
- Reduced saving throw total size to a stronger but balanced value.
- Added responsive layouts that prevent initiative and native trait editors from overlapping adjacent controls.

## Changes in version 1.8.8

- Identification now posts a separate standard Foundry roll for every item, including sound and expandable roll terms.
- Reworked HP controls into borderless heart, shield, and drop-shaped indicators.
- Increased saving throw totals and corrected native-editor gear alignment and dark-theme contrast.

## Changes in version 1.8.7

- Each item identification now makes its own Spellcraft roll and displays that roll with the matching result.
- Reworked the statistics HP display into compact, fillable health vessels.
- Improved saving throw emphasis, narrow combat layouts, and dark-theme contrast.
- Applied the selected personal background theme to the item-identification window.

## Changes in version 1.8.6

- Language chips now show only the Foundry tooltip, with speakers listed vertically.
- Fixed token-gallery filtering and compatibility warnings from Token Variant Art and Monster Knowledge.
- Restored the original bold combat-bonus typography and applied it consistently to every combat check.

## Changes in version 1.8.5

- Party token cards now have descriptive Russian names, bilingual search, stable square previews, and a larger hover preview.
- Saving throws, combat bonuses, initiative, size, travel speed, and language tooltips have been aligned and made easier to read.
- Fixed keyboard submission errors in the party-token gallery.

## Changes in version 1.8.4

- Rebuilt the defense statistics row with AC shields, combined saving-throw bonuses and a combined initiative control.
- Added visible language-speaker hints that respect player privacy and GM visibility.
- Added 399 bundled party-token choices and made `green-blank.webp` the default party image.
- Removed deprecated chat roll access and the fast-healing reapply action.
- Moved the public party snapshot out of actor flags and coalesced sheet renders to reduce third-party hook traffic.

## Changes in version 1.8.3

- Statistics stay inside their column, use compact horizontal category tabs, and adapt ability and movement fields to the sheet width.
- Special defenses are grouped by damage, energy, and conditions, with corrected Russian labels.
- Item identification supports all-items and selective modes.
- Fast-healing undo and reapply actions are available from the chat-message context menu.
- Removed unused metagame visibility options from the party settings.

## Changes in version 1.7.7

- Party Folder no longer changes the layout of Foundry's global tooltips.
- Clearing exploration activities now removes every assigned check.
- Access to party metagame settings is controlled by a minimum user role and defaults to Assistant GM.

## Changes in version 1.7.6

- Party background and accent selections are stored on the current Foundry user.
- Each player can use a different theme, including when several accounts share one browser installation.
- Existing client theme choices are migrated to the current user on first launch.

## Changes in version 1.7.5

- Improved dark-theme contrast for Perception, exploration controls and empty activity slots.
- Restored readable stash member weights, search text, item controls, and currency values.
- Kept dark icons on the pale exploration and currency buttons.

## Changes in version 1.7.4

- The spell conversion window in the stash now uses the native PF1 actor-sheet layout.
- When Pathfinder 1e Ru Improvements is active, potion, wand, and enabled scroll conversions offer its consumable image picker.
- Ru Improvements integration is optional and is never called when that module is disabled.

## Changes in version 1.7.3

- Restored the original equal-width, centered layout of the three saving throws while keeping them clickable.

## Changes in version 1.7.2

- Fortitude, Reflex, and Will saves can now be rolled directly from each member's overview row.
- Made the primary-tab decorations visible without becoming bright in the dark theme.

## Changes in version 1.7.1

- The beige theme now uses the original PF1 parchment texture.
- Reworked the dark theme around a near-black base with muted, readable text, borders, fields, and accents.

## Changes in version 1.7.0

- Replaced the beige background with a lighter neutral paper tone.
- Brightened the brown, burgundy, and blue header colors.
- Accent selection now changes only the party header.
- Improved panel, field, border, and text contrast for the dark background.

## Changes in version 1.6.9

- Added independent client settings for light, beige, and dark party-menu backgrounds.
- Added green, dark-brown, burgundy, and blue accent themes.

## Changes in version 1.6.8

- Corrected the displayed Russian skill label from "Полет" to "Полёт".

## Changes in version 1.6.7

- Renamed the displayed Russian label for darkvision to "Ночное зрение".

## Changes in version 1.6.6

- Added a GM-only setup window for hiding or replacing each party member's senses and languages in the player-facing party menu.
- Real actor data remains unchanged and visible to the GM.

## Changes in version 1.6.5

- Increased the quantity input hit area for top-level stash items without changing nested container items.

## Changes in version 1.6.4

- Restored the previous quantity field size for top-level stash items.
- Kept the adjusted spacing only for items nested inside stash containers.

## Изменения версии 1.6.3

- Поле количества вложенного предмета больше не перекрывает кнопку увеличения.

## Изменения версии 1.6.2

- Кнопки уменьшения и увеличения количества у вложенных предметов собраны в компактную группу рядом со значением.

## Изменения версии 1.6.1

- Цена, количество и вес предметов редактируются прямо в раскрытом контейнере тайника.
- Для количества вложенных предметов добавлены кнопки уменьшения и увеличения.
- Работа с полями вложенного предмета больше не запускает его перетаскивание.

## Изменения версии 1.8.2

- Статистика полностью удерживается в правой колонке, а карточки характеристик получили итоговое значение по центру.
- Скорости собраны в компактный ряд с иконками; в защите добавлены БМА, ЗБМ, МБМ и бонусы атак.
- Текущие ПЗ не могут превышать максимум, а особые защиты редактируются через штатные окна PF1.
- Добавлен выбор видимости статистики для игроков; мастер всегда видит всех участников папки партии.
- Быстрое лечение можно отменить или применить повторно по ПКМ.
- Улучшены таблицы и сообщения массового опознания предметов.

## Изменения версии 1.8.1

- Правая часть статистики больше не перекрывает боковую панель путешествия.
- Характеристики собраны в компактную горизонтальную строку и получили системные броски; добавлен бросок инициативы и иконки испытаний.
- Временные и нелетальные ПЗ получили отдельные голубой и серый слои на полосе здоровья.
- Быстрое лечение напоминает о себе в ход персонажа и применяется кнопкой из чата.
- Особые защиты получили расширенные поля и переход к нативному редактору листа персонажа.
- В опознании появился общий бросок Колдовства выбранным участником партии и настройка автоматического опознания успешных предметов.
- Пустые числовые значения теперь сохраняются как ноль.

## Изменения версии 1.8.0

- Во вкладку статистики возвращена боковая панель путешествия партии.
- Исправлено переключение всех четырёх категорий статистики, элементы сделаны крупнее и нагляднее.
- В таблицах опознания добавлены вертикальные разделители; немагические предметы больше не выводятся.

## Изменения версии 1.7.9

- Статистика использует всю ширину листа и разделена на четыре наглядные вкладки.
- Числовые поля принимают как новое значение, так и относительное изменение в формате `+5` или `-5`.
- Все виды КБ отображаются щитками, а управление опознанием тайника стало компактнее.
- Исправлено наложение поля веса на кнопку опознания.

## Изменения версии 1.7.8

- Вкладка «Исследование» заменена на «Статистику» без механики активностей; боковой расчёт передвижения партии сохранён.
- В статистике собраны редактируемые характеристики, ПЗ, скорости, размер, инициатива, испытания, КБ, УкМ и особые защиты персонажей.
- В тайник добавлены быстрые кнопки опознания и окно «Опознавание предметов» с отдельными таблицами опознанных и неопознанных предметов.
- Окно опознания показывает ауру, уровень заклинателя и СЛ опознания, включая предметы внутри контейнеров.

## Изменения версии 1.6.0

- Подписи щитов дополнительных видов КБ полностью показывают названия «Касание» и «Врасплох».
- Из обзора партии можно бросать МБМ, атаку ближнего боя и дистанционную атаку.

## Изменения версии 1.5.9

- Исправлен перенос вложенных предметов: из раскрытого контейнера в верхний уровень тайника переносится сама вещь, а не рюкзак.
- При переносе вложенной вещи актёру создаётся только выбранный предмет, после чего он удаляется из контейнера тайника.
- Раскрытые контейнеры оформлены как в PF2e: вложенные строки выровнены по колонкам и соединены тонкими линиями, без шкалы заполненности.
- КБ касания и КБ врасплох перенесены в отдельные щиты; боевые показатели перестроены в порядке БМА, ЗБМ, МБМ, ближний и дистанционный бой.

## Изменения версии 1.5.8

- Меню партии показывает только персонажей, которые непосредственно находятся в папке партии.
- В обзор добавлены дополнительные виды КБ и боевые бонусы.
- Добавлены настройки приватности чувств и языков, а также включения и максимума геройских очков.
- Контейнеры в тайнике можно раскрывать и наполнять перетаскиванием без открытия листа предмета.

## Изменения версии 1.5.7

- Убраны массовые предупреждения об устаревших `Actor#data` и `Item#data`, возникавшие при изменении состояний, предметов и других данных актёра.
- Старые структуры данных тайника по-прежнему читаются, но только как собственные поля обычных объектов, без обращения к устаревшим геттерам документов Foundry.

Модуль для Foundry VTT v11 и Pathfinder 1e 9.6. Добавляет актёра-партию и отдельную лист-папку партии в стиле PF2e: обзор, исследования, общий тайник и перетаскиваемую иконку партии.

Версия 1.0.13 добавляет геройские очки партии: `Shift+клик` по броску тратит очко на `+8` перед броском, а ПКМ по броску в чате позволяет потратить очко на `+4` к уже выпавшему результату.

## Установка

1. Распакуйте папку `pf1e-party-folder` в `FoundryVTT/Data/modules/`.
2. Перезапустите Foundry VTT.
3. Включите модуль в мире PF1e.
4. ГМ заходит в мир: актёр `The Party` создаётся автоматически.
5. Игроки открывают актёра партии или верхнюю карточку партии в списке актёров.

## Что есть

- Оформление листа партии в стиле встроенного меню партии Pathfinder Second Edition для Foundry v13.

### Обзор

- Языки всей партии.
- Все навыки партии с лучшим бонусом, видимым именем лучшего персонажа и броском по кнопке.
- Отдельная вкладка навыков знаний.
- По каждому участнику: КБ, испытания, Восприятие, HP и особые чувства.

### Исследование

- Скорость путешествия партии по самому медленному участнику.
- Скорость, Восприятие и HP каждого участника.
- Слоты активностей исследования.
- Настройка активности: название, навык, доп. бонус и СЛ.
- Общий бросок всех активностей.
- Кнопка долгого отдыха: восстанавливает HP до максимума у доступных владельцу персонажей.

### Тайник

- Общая валюта партии.
- Общая ценность: монеты + предметы тайника.
- Общий вес предметов тайника.
- Drag & drop предметов в тайник.
- Раскладка предметов по разделам тайника следует тем же PF1e-типам, что и инвентарь актёра.
- При переносе заклинания в тайник открывается PF1e-выбор: зелье, свиток, жезл или само заклинание.
- Открытие и редактирование параметров/описания предмета кликом по строке в тайнике.
- Разделение стопки предметов на указанное количество.
- Быстрое изменение цены, количества и веса прямо в строке тайника; нулевая стопка остаётся в списке и зачёркивается.
- Кнопки `+` и `−` количества реагируют сразу; при наведении на цену редактируется цена одной штуки, а строка показывает общую цену стопки.
- Если предмет перетащен из листа персонажа и пользователь владеет этим листом, предмет перемещается. Если удерживать Ctrl при переносе, предмет копируется.
- Передача предмета из тайника выбранному участнику.
- Ручное создание предмета прямо в категории тайника.
- Распределение монет поровну между доступными участниками партии; остаток остаётся в тайнике.

### Настройки

- Вид кнопки партии в папке актёров: белая иконка или выровненный круг с картинкой партии.

## Важно

PF1e хранит часть данных иначе, чем PF2e, поэтому модуль использует несколько резервных путей данных для навыков, языков, скорости, КБ, испытаний, валюты и предметов. Если в вашей сборке PF1e 9.6 конкретный лист или сторонний модуль хранит данные нестандартно, может понадобиться небольшая адаптация путей в `scripts/pf1e-party-folder.js`.
