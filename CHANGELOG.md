# Changelog

## 0.3.1 — 2026-12-31

- **3 518 strings re-aligned with the official translation**: every string that both catalogues
  translate now has exactly the text of the official `uk.po` in frappe 16.69.1 and erpnext 16.64.2
  (18 356 shared strings, no differences). Before that, this app overrode them with older wording,
  for example `Pincode` was «Пін-код» instead of «Поштовий індекс».
- No strings added or removed: 22 762 in total. Machine translation without proofreading: the 4 188
  strings of 0.3.0 and about 120 older ones.

## 0.3.0 — 2026-12-31

- **4 188 new strings** of frappe 16.69.1 and erpnext 16.64.2 (30 December 2026) that neither the
  official `uk.po` nor this catalogue had: 2 629 from Frappe, 1 559 from ERPNext. With this app those
  releases have no untranslated strings (23 118 of 23 118; the official file alone has 18 890, 81.7 %).
- **They are machine translation, not proofread.** Each one is marked in `uk.po` with the comment
  `# machine translation, not proofread`. Machine strings in total: 10 302 of 22 762 (45.3 %).
- No existing string was changed or removed.
- Known problem, now stated in the README: the official file has grown a lot since October, and 3 518
  of the 18 356 strings both catalogues translate differ. On the newest releases this app overrides
  them with its older wording.
- `__version__` in the package now matches the release (it still said 0.1.0).

## 0.2.5 — 2026-10-17

- **HR strings that live in ERPNext rather than HRMS** — the Employee form and its fields, Holiday
  List, Department, Designation, Driver, Employee Advance, Expense Claim, the HR roles and the
  messages about employees: 198 strings proofread and approved in the official Crowdin project,
  using the same names as the proofread HRMS file. `Employee` is now «Працівник» everywhere; 42
  strings here (10 of them already approved upstream) still said «співробітник».
- Errors fixed: fields and messages of the Holiday List form said «Список вихідних» / «Перелік
  свят» while the document itself is «Календар святкових днів»; blood groups had a stray space and
  `O-` had lost its minus; the education levels were shifted by one («Under Graduate» was
  «Бакалавр»); the Employee `Exit` tab read «Вихід»; `Payroll Payable` read «Розрахунок заробітної
  плати оплачується»; delivery messages called the driver «драйвер».
- 18 574 of 18 673 strings (99.5 %); 6 114 of them still machine-translated.

## 0.2.4 — 2026-10-16

- **Frappe's administrator tools from 16.35–16.52** — the new print format builder, automations
  (flows, runs, triggers), printing (Typst, WeasyPrint, paper sizes), workspaces, sidebars, Kanban
  v2 and list layouts: 796 strings proofread or translated and approved in the official Crowdin
  project.
- **More names aligned with Ukrainian accounting usage**, here and in Crowdin: `Workstation` →
  «Робочий центр» (as in BAS/1С; was «Робоча станція»), bank `Clearance` → «Проходження по банку»,
  `Bank Transaction` → «Банківська операція», `Stock Closing Entry` → «Закриття складського
  періоду», `Stock Settings` → «Налаштування запасів», `Warranty Claim` → «Гарантійна претензія»,
  `Sales Team` → «Команда з продажу», `Asset Depreciation Ledger` → «Відомість амортизації
  активів»; `App` → «Застосунок» and `Project` → «Проєкт» (2019 spelling) everywhere — 388 strings
  re-approved upstream.
- Errors fixed: «Біжи» for `Run`, «Артикул 1…5» for the BOM Search item fields, «Список фільтрів»
  for `List Filter`, «Зміст проекту» for `Project Summary`, «Налаштування продаж», untranslated
  `Header`.
- 18 574 of 18 673 strings (99.5 %). Source counts in the README are now taken per string from the
  layer that supplied its final text.

## 0.2.3 — 2026-10-16

- **772 new ERPNext strings from 16.35–16.52** — accounting, stock, manufacturing, CRM, the new
  onboarding steps and saved list views, the Stock Valuation Comparison report — proofread or
  translated and approved in the official Crowdin project.
- **ERPNext names aligned with Ukrainian accounting usage**, here and in Crowdin: `Company` →
  «Організація» (as in BAS/1С), `Stock Ledger` → «Складський регістр», `Payment Entry` → «Платіж»,
  `Accounting Period` → «Обліковий період», `Pricing Rule` → «Правило ціноутворення», `Quality
  Action` → «Захід щодо забезпечення якості», `Production Plan` → «План виробництва»; machine
  errors fixed in Crowdin («Quotation» had been «Цитата», «Lead» — «Свинець», «Batch» — «Пакет»).
- 17 719 of 18 673 strings (94.9 %).

## 0.2.2 — 2026-10-15

- **Interface names aligned in the official Crowdin project and here:** `Print Format` →
  «Друкована форма», `Kanban Board` → «Канбан-дошка», `Desk` → «Робоче місце», `Dock` →
  «Док-панель», `Shortcut` → «Ярлик», `Role Profile` → «Профіль ролей», `Number Card` → «Числова
  картка», `Customization` → «Кастомізація» — with every message that uses them (197 strings
  re-approved upstream). Two of these had been wrong here: «Роль профілю» and «Номер картки».
- 69 more strings from Frappe 16.35–16.52 that depended on those names.
- 16 946 of 18 673 strings (90.8 %).

## 0.2.1 — 2026-10-15

- **709 new strings of the everyday Frappe interface** (data import, roles and permissions, workspace
  restore, user settings, search, Kanban cards, email composer, onboarding) — strings added in
  Frappe 16.35–16.52. Machine translations already in the official Crowdin project were proofread:
  316 kept, 175 corrected (for example the number suffix «Ar», Indian *arab*, had been rendered
  «Доповнена реальність» — augmented reality), 218 missing ones translated. All 709 are approved
  there, so they also reach the official `uk.po`.
- 16 854 of 18 673 strings (90.3 %); still 0 differences with the official file in shared strings.

## 0.2.0 — 2026-10-15

Ukrainian now ships in Frappe and ERPNext themselves (approved strings from the official Crowdin
project, about 15 % of the interface). This release makes the app a complement to that file
instead of a replacement:

- **Agrees with the official `uk.po`.** 0.1.0 overrode about 2 140 strings that are now proofread
  upstream with older wording; in 0.2.0 every string both catalogues translate is identical
  (0 differences in 2 840 shared strings).
- **New top source: 2 946 strings proofread and approved in the official Crowdin project.**
- **Rebuilt against `version-16-hotfix` `main.pot`** (Frappe v16.52, ERPNext v16.51): 16 145 of
  18 673 strings (86.5 %). Against the current releases 0.1.0 covered 85.2 %; the 99 % it reported
  was measured against September `main.pot`. About 2 500 strings added in 16.35–16.52 are not
  translated yet.
- **Machine share down** from 8 190 strings (50 %) to 6 375 (39.5 %).
- **Terminology aligned with the official project:** `Item` → «Номенклатура» (no more «товар» /
  «предмет»), `Submit` → «Провести», `Valuation Rate` → «Собівартість», `Work Order` →
  «Замовлення на виробництво», and document names `Stock Entry` → «Рух ТМЦ», `Delivery Note` →
  «Видаткова накладна», `Sales Invoice` → «Рахунок-фактура (продаж)», `Material Request` →
  «Заявка на матеріали», `Stock Reconciliation` → «Інвентаризація» and others, including messages
  where they appear in oblique cases.
- Strings that moved between `frappe` and `erpnext` keep their translation.
- `msgfmt --check` clean.

## 0.1.0

First public release. Catalogue built against Frappe 16 / ERPNext 16 `main.pot` from `develop`:
16 304 of 16 469 strings (99.0 %), `msgfmt --check` clean.

Assembled from the community `version-14` corpus and the community Crowdin project, with 847
corrections of demonstrable errors in them (`Job Card` had been «Карта вакансій», `Pick List`
had been the imperative «Виберіть список», `Liability` had been «Відповідальність»), and 8 190
machine-translated strings for text nobody had translated before.
