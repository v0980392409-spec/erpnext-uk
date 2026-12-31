# Ukrainian translation for Frappe and ERPNext

**Український інтерфейс для ERPNext 16.** Ставиться окремим застосунком, ядро не змінює,
оновлення ERPNext його не зачіпає. Доповнює офіційний переклад: у випусках кінця грудня 2026
(frappe 16.69.1, erpnext 16.64.2) офіційний `uk.po` покриває 81,7 % рядків, разом із цим
застосунком перекладено всі 23 118. У випусках жовтня 2026 офіційний файл мав близько 15 %.

> **Майже половина каталогу — машинний переклад без вичитки людиною: 10 302 рядки з 22 762 (45,3 %).**
> З них 4 188 додано у версії 0.3.0. Прочитайте розділ «Quality» нижче, перш ніж ставити на робочу базу.
>
> **На найновіших випусках застосунок замінює 3 518 офіційних рядків своїм старішим текстом**,
> часто гіршим. Подробиці — у розділі «What this is».

---

## What this is

A gettext catalogue that gives Frappe and ERPNext a fuller Ukrainian interface.

Since September 2026 Ukrainian is a target language of the official Frappe Crowdin project
([frappe/frappe#42525](https://github.com/frappe/frappe/issues/42525)), and the sync bot ships
`uk.po` in both `frappe` and `erpnext`. Crowdin exports **only approved strings**; the rest shows
in English. How much that is depends on your release:

| Release | Strings | Official `uk.po` | With this app |
|---|---:|---:|---:|
| frappe 16.52.0 + erpnext 16.51.1 (October 2026) | 18 673 | 2 846 (15.2 %) | 18 667 (99.9 %) |
| frappe 16.69.1 + erpnext 16.64.2 (30 December 2026) | 23 118 | 18 890 (81.7 %) | 23 118 (100 %) |

This app fills the gap. It is a Frappe app whose only content is `locale/uk.po`. Frappe merges
catalogues across all installed apps, and an app installed after `frappe` and `erpnext`
overrides their strings. Nothing in core is patched, so upgrades do not touch it.

**Where it disagrees with the official translation.** The official text is the reference: this
catalogue was aligned with it in October 2026 (102 differences in 2 846 shared strings). Since then
the official file has grown more than six times, and the older strings here have not been re-aligned
yet. Against the 30 December releases both catalogues translate 18 356 strings, and **3 518 of them
differ**. An app installed later wins, so on those releases installing this app replaces 3 518
official strings with its own older wording, which is often the worse one. Until they are
re-aligned, weigh that against the 4 228 strings that would otherwise stay in English.

Unofficial community project. Not affiliated with or endorsed by Frappe Technologies.

## Quality — read this before installing

The catalogue is assembled from six sources, and they are not of equal quality:

| Source | Strings | Human-written? |
|---|---:|---|
| Official Crowdin project, proofread and approved by this author | 6 191 | yes |
| Community corpus from `version-14` CSVs | 3 718 | yes, 8 named translators |
| Community Crowdin project, this author's own work | 1 921 | yes |
| Corrections applied over the human sources | 630 | no (they fix human strings) |
| **Machine translation, not proofread (up to 0.2.5)** | **6 114** | **no** |
| **Machine translation, not proofread (added in 0.3.0)** | **4 188** | **no** |
| **Total** | **22 762** | |

Each string is counted once, by the layer that supplied its final text.

The older machine layer covers strings nobody had translated — mostly validation messages, error text,
field help and rarely-seen screens. It was produced string by string against the `#.` context
comments in `main.pot`.

The 0.3.0 layer covers every string of frappe 16.69.1 and erpnext 16.64.2 that neither the official
file nor this catalogue had: the Flow AI assistant, Studio, one-click mailbox setup, the new sidebars,
the BOM browser, project costing and the valuation rate breakdown, and new error messages. It was
translated by an AI model following the glossary below. Each of these entries carries the comment
`# machine translation, not proofread` in `uk.po`, so you can find them with `grep`.

Both layers were checked by script for placeholder and tag integrity, and the whole catalogue passes
`msgfmt --check`. Neither has been read by a human end to end.

What that means in practice: the parts of the UI you see every day are largely human-translated,
and the most visible ones are proofread in the official project. The deeper you go into rare error
messages, the more likely you are to meet a machine string.

A few strings stay in Latin deliberately: HTTP verbs, field and queue identifiers, paper sizes,
barcode types, font and product names. On older 16.x releases some strings that were later
reworded or removed still show in English (about 330 on frappe 16.51.0 with erpnext 16.50.0).

## Install

```bash
cd ~/frappe-bench
bench get-app https://github.com/v0980392409-spec/erpnext-uk
bench --site YOUR-SITE install-app erpnext_uk
bench compile-po-to-mo --app erpnext_uk --locale uk
bench --site YOUR-SITE clear-cache
```

Upgrading from 0.1.0: `bench update --apps erpnext_uk` or `git pull` in `apps/erpnext_uk`,
then the last two commands above.

Then set the language: **Settings → System Settings → Language → Ukrainian**. Each user can
override it in their own profile; a user whose language is empty follows System Settings.

**Reload the browser with a hard refresh** (`Ctrl+Shift+R` / `Cmd+Shift+R`). Frappe embeds the
translation dictionary into the page when it is generated, so a tab opened before installation
keeps the old one and looks untranslated.

Built against frappe 16.69.1 and erpnext 16.64.2 (30 December 2026); strings from the October 2026
releases are kept. Older 16.x versions work too; strings that do not exist there are simply ignored.

## Found a bad translation?

That is the most useful thing you can contribute — every reported string turns a machine
guess into a checked one.

- **Best: fix it in the official Crowdin project** ([crowdin.com/project/frappe](https://crowdin.com/project/frappe),
  language Ukrainian). Once approved there it reaches Frappe/ERPNext releases and this catalogue.
- **Or open an issue** here with the English original and what you saw. That is enough.
- **Or open a pull request** against `erpnext_uk/locale/uk.po`.

`uk.po` is generated from source layers, so a PR editing it is merged by hand into those layers
and the file is regenerated. Your change is kept and credited; it just does not survive as a
commit to the `.po` itself.

## Where the translations come from

The base is the community's own work, which had been stranded: Ukrainian existed as `uk.csv`
in both repositories on `version-14`, from before the gettext migration, and in a community
Crowdin project (`crowdin.com/project/erpnext-translations`) that was never connected to the
repositories. Since September 2026 the most visible strings are also proofread in the official
Crowdin project, and that work is taken back here with priority over everything else.

Translators of the version-14 corpus, whose work is the foundation of this catalogue:
**laser**, **dvortsov**, **p.kulinich**, **oa.service.online**, **vsevsimlutsk**, **meghna90**,
**oddooptronix**, and **v0980392409**.

Terminology follows Ukrainian accounting usage rather than literal English, and the same terms are
used in the official Crowdin project: `Item` → «Номенклатура», `Party` → «Контрагент», `Submit` →
«Провести», `Stock Entry` → «Рух ТМЦ», `Delivery Note` → «Видаткова накладна», `Valuation Rate` →
«Собівартість», `Trial Balance` → «Оборотно-сальдова відомість», `Blanket Order` → «Рамкове
замовлення», `Print Format` → «Друкована форма», `Kanban Board` → «Канбан-дошка», `Desk` →
«Робоче місце», `Company` → «Організація», `Stock Ledger` → «Складський регістр», `Payment Entry` →
«Платіж», `Workstation` → «Робочий центр», `Bank Transaction` → «Банківська операція», `App` →
«Застосунок», `Project` → «Проєкт».

## Status upstream

The proper home for this work is the official Crowdin project, and that is where proofreading now
happens. The official `uk.po` grew from about 15 % in October to 82 % at the end of December 2026, so
this app matters less than it did. It stays useful for older 16.x releases and for the new strings
that are not yet approved upstream.

## Maintenance, honestly

This is a by-product of the daily work of [OpenOblik](https://openoblik.com.ua) — an ERPNext
implementation practice in Ukraine: Ukrainian localization, migration from 1C and BAS, hosting
and support. Ukrainian documentation for ERPNext and a public demo of the Ukrainian interface are
at [openoblik.com.ua/docs](https://openoblik.com.ua/docs) and
[openoblik.com.ua/demo](https://openoblik.com.ua/demo). The catalogue is
rebuilt after proofreading batches in the official project, so that it keeps agreeing with the
official file, and against new ERPNext releases. Issues and pull requests are welcome and will be
answered, but this is not a funded effort — please read the Quality section and set your
expectations from it.

## License

GPL-3.0-or-later. The catalogue derives from `frappe/erpnext` (GPL-3.0) and `frappe/frappe`
(MIT); the combined work follows the stricter of the two.
