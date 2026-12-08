# mazini

[![npm](https://img.shields.io/npm/v/mazini)](https://www.npmjs.com/package/mazini)
[![npm downloads](https://img.shields.io/npm/dm/mazini)](https://www.npmjs.com/package/mazini)
[![jsDelivr](https://img.shields.io/jsdelivr/npm/hm/mazini)](https://www.jsdelivr.com/package/npm/mazini)
[![CI](https://github.com/forzagreen/mazini-js/actions/workflows/ci.yml/badge.svg)](https://github.com/forzagreen/mazini-js/actions/workflows/ci.yml)

**Arabic verb conjugator for JavaScript / TypeScript.** Give it a root and a pattern (وزن) and it
returns every form of the verb: the past, the three non-past moods, the imperative, active and passive,
in all thirteen persons, plus the participles and the مصدر — 119 slots, fully vocalised, with the
attested alternative spellings where Arabic has them.

It is a pure-TypeScript port of Arabic Wiktionary's conjugation engine,
[`وحدة:ar-verb`](https://ar.wiktionary.org/wiki/وحدة:ar-verb) (itself descended from
[`Module:ar-verb`](https://en.wiktionary.org/wiki/Module:ar-verb) on English Wiktionary), and it is
verified two ways:

- **Against the book.** Every one of the **16,593 printed forms** of the 495 paradigms in
  أنطوان الدحداح, *معجم تصريف الأفعال العربية* — the reference work on the subject, transcribed and
  published as the [`ar-conjugation`](https://github.com/forzagreen/ar-conjugation) dataset — is among the forms
  the engine generates.
- **Against the original.** For **7,884 inputs** (every root × pattern combination of a 154-root grid,
  plain, passive and assimilated, plus every book verb) the output is **byte-identical** to the Lua
  module's: 744,356 forms, footnotes and metadata fields, and the same 201 rejected inputs.

- **Pure JS, zero dependencies, no data files.** ESM + CommonJS, typed. Node 18–24 and every browser.
- **~90 KB**, nothing downloaded at runtime. The optional [lexicon](#is-it-a-verb-the-attested-verb-lexicon)
  of attested verbs is a separate 55 KB entry point.

> Named after **أبو عثمان المازني** (Abū ʿUthmān al-Māzinī, d. 863), whose كتاب التصريف is the first
> standalone treatise on Arabic morphology.

## Live demo

**[forzagreen.github.io/mazini-js](https://forzagreen.github.io/mazini-js/)** — conjugate any verb in
the browser, and run the 16,593 book assertions yourself. By default the page keeps to the verbs the
lexicon lists (the pattern menu shows which ones exist for a root); untick «الأفعال الواردة في المعجم الحاسوبي فقط»
to conjugate any root on any pattern.

## Install

```bash
npm install mazini
```

## Usage

```ts
import { conjugate } from "mazini";

const v = conjugate("كتب", "فعَل يفعُل");
v.slots.past_3ms[0].form; // "كَتَبَ"
v.slots.ind_3ms[0].form; // "يَكْتُبُ"
v.slots.imp_2fs[0].form; // "اُكْتُبِي"
v.slots.ap[0].form; // "كَاتِب"
v.verbType; // "فعل ثلاثي مُجرَّد صحيح سالم"

// A pattern can be given by its Arabic name or its form code; both take the same options.
conjugate("قول", "أفعل").slots.past_3ms[0].form; // "أَقَالَ"
conjugate("علم", "V").slots.vn[0].form; // "تَعَلُّم"
conjugate("كتب", "I", { vowels: { past: "a", nonpast: "u" } }); // same as "فعَل يفعُل"

// Two switches, the same ones {{تصريف}} takes on the wiki:
conjugate("أخذ", "افتعل", { reduced: true }).slots.past_3ms[0].form; // "اِتَّخَذَ" (assimilated affix)
conjugate("علم", "فعِل يفعَل", { passive: true }); // a full personal passive for a verb the engine would default to impersonal
conjugate("جلس", "فعَل يفعِل", { passive: "ipass" }); // impersonal (جُلِسَ عَلَيْهِ only); also "pass", "nopass"

// The assimilated shape exists only for some roots; the engine, like the wiki, applies it to any:
reducible("سمع", "تفعّل"); // true: اِسَّمَّعَ
reducible("كتب", "تفعّل"); // false: no *اِكَّتَّبَ
```

Without `passive`, the engine guesses the passive from the pattern, and the guess is often wrong for form I
(it gives جلس a full passive, *جُلِسْتُ). For a listed verb, `lexiconPassive` (below) gives it from the
verb's transitivity instead.

The result's `slots` is a map from slot name (`past_3ms`, `ind_pass_2fp`, `juss_1p`, `imp_2fp`, `ap`,
`pp`, `vn`, …) to the list of forms for that slot, each `{ form, footnotes }`; a slot the verb lacks is
absent. Alongside it: `lemma`, `verbForm`, `wazn`, `radicals`, `weakness`, `passive` (the passive type),
`irregular`, `morphPatterns`, `hasActive` / `hasPassive`, `uncertainSlots` (slots shown as `"?"`, i.e. a
form-I مصدر or participle the root alone cannot predict), `verbType` and `classification`.

Roots may be written `كتب`, `ك ت ب` or `ك_ت_ب`; hamza seats fold to `ء` and `ى` to `ي`. Bad input throws a
`MaziniError` whose `code` is stable (`bad_root`, `unknown_wazn`, `reduced_not_applicable`, `bad_option`, …).

```ts
import { WAZNS, SLOTS, PERSON_NUMBERS, classifyTriliteralVerb, loose } from "mazini";
WAZNS; // the 22 patterns: name, form code, vowels, مجرد/مزيد class
classifyTriliteralVerb("ق", "و", "ل"); // "معتل أجوف واوي"
loose("فَعَلَا") === loose("فَعَلا"); // the comparison the book tests use
```

## Is it a verb? The attested-verb lexicon

The engine conjugates any root on any pattern, and most of those combinations are not words. The
`mazini/lexicon` entry point says which are, and whether each is transitive, from the **24,188 verbs over
7,626 roots** of
[جداول إحصاء الأفعال العربية](https://github.com/m-bakni/arabic-morphology) (Marwan al-Bawwab and Yahya Mir
Alam, CC BY 4.0):

```ts
import { attestedWazns, isAttested, lexiconPassive, lexiconRoots, transitivity, LEXICON_INFO } from "mazini/lexicon";

isAttested("كتب", "فعَل يفعُل"); // true
isAttested("كتب", "افعوعل"); // false
attestedWazns("كتب"); // ["فعَل يفعُل", "فعَل يفعِل", "فعّل", "فاعل", "أفعل", "تفعّل", "تفاعل", "افتعل", "استفعل"]
transitivity("جلس", "فعَل يفعِل"); // "intransitive" (ل); also "transitive" (م), "both" (ك), null if not listed
lexiconPassive("جلس", "فعَل يفعِل"); // "ipass": an intransitive verb's passive is impersonal
lexiconPassive("فهم", "فعِل يفعَل"); // "pass": a transitive one's is full, فُهِمْتُ
conjugate("جلس", "فعَل يفعِل", { passive: lexiconPassive("جلس", "فعَل يفعِل") });
lexiconRoots().length; // 7626
LEXICON_INFO; // { sourceUrl, sourceCommit, sourceDate, roots, verbs }
```

Roots and patterns are written as for `conjugate`. The data is a 52 KB string decoded on first use (a few
milliseconds); importing `mazini` alone bundles none of it, and `conjugate` is never restricted by it: no
list of a living language is complete, so an absence means "not listed", not "not a verb".

## What it does not do (yet)

It conjugates from a root and a pattern, which is what every caller on Arabic Wiktionary does. The Lua
module can also take a written, vocalised verb and infer its root (`infer_radicals`), accept per-slot
overrides, and render the wikitext table; none of that is ported. The subjunctive, jussive, participles
and مصدر are generated but are outside the book's tables, so they are verified only against the Lua
module, not against print.

## Development

```bash
npm install
npm test            # hamza, book, golden, loose, api
npm run build:demo && npm run serve:demo
python3 tools/gen_golden.py --ar-verb DIR   # regenerate test/fixtures/ from the module's source checkout (needs luajit)
python3 tools/gen_lexicon.py --source DIR   # regenerate src/lexicon-data.ts from a checkout of arabic-morphology
```

`test/fixtures/` is generated by `tools/port_fixtures.py` in the private repository that maintains the Lua
module and the book transcription:
`golden.jsonl.gz` (the module's output for 7,884 inputs), `hamza.jsonl.gz` (every hamza-seating call it
made), `loose.jsonl.gz` (the normaliser's parity set), `book/` (the 495 paradigms as CSV) and
`MANIFEST.json` (the upstream commit).

A Python port with the same API and the same tests: [`mazini`](https://github.com/forzagreen/mazini).

## Licence

© 2026 Wael Tellat. Released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [LICENSE](LICENSE).
