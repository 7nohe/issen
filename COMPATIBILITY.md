# textlint compatibility

日本語版: [COMPATIBILITY.ja.md](COMPATIBILITY.ja.md)

issen reimplements rules from `textlint-rule-preset-ja-technical-writing`. This
file says exactly what that buys you, measured rather than asserted.

## What "compatible" covers

Three things, and nothing else:

1. **Rule IDs.** The same names, under the same `ja-technical-writing/` prefix.
2. **Output shape.** `--format textlint` emits the JSON array textlint's own
   formatters read, `loc` and `fix` included. All eleven stock formatters
   consume it.
3. **Findings.** On the rules issen implements, the same rule at the same
   character offset.

It is not a port of the textlint platform. There is no plugin system, no
`.textlintrc`, and a rule from npm will not load.

## Rules

Seventeen of the preset's twenty-three rules are implemented.

| Rule | Implemented |
| --- | --- |
| sentence-length | yes |
| max-comma | yes |
| max-ten | yes |
| max-kanji-continuous-len | yes |
| no-mix-dearu-desumasu | yes |
| ja-no-mixed-period | yes |
| no-doubled-conjunction | yes |
| no-doubled-conjunctive-particle-ga | yes |
| no-doubled-joshi | yes |
| no-dropping-the-ra | yes |
| no-double-negative-ja | yes |
| no-nfd | yes |
| no-invalid-control-character | yes |
| no-zero-width-spaces | yes |
| no-exclamation-question-mark | yes |
| no-hankaku-kana | yes |
| ja-no-weak-phrase | yes |
| arabic-kanji-numbers | no |
| ja-no-successive-word | no |
| ja-no-abusage | no |
| ja-no-redundant-expression | no |
| ja-unnatural-alphabet | no |
| no-unmatched-pair | no |

## Measurement

Both tools were run over the same corpus, with every rule at its preset default.

| | |
| --- | --- |
| textlint | 16.2.6 |
| preset | textlint-rule-preset-ja-technical-writing 13.0.0 |
| issen | 0.1.0 |
| config | `{ "rules": { "preset-ja-technical-writing": true } }` |

| Corpus | Commit | Files | Bytes |
| --- | --- | ---: | ---: |
| kubernetes/website `content/ja` | 49d8e37 | 640 | 5,703,176 |
| reactjs/ja.react.dev `src/content` | 8a0810d | 222 | 4,502,625 |
| asciidwango/js-primer `source` | b4f2bb0 | 88 | 1,429,245 |
| | | **950** | **11,635,046** |

Findings are compared as a multiset of `(rule, character offset)` per file.

| Rule | Same | issen misses | issen adds |
| --- | ---: | ---: | ---: |
| no-mix-dearu-desumasu | 6014 | 21 | 96 |
| sentence-length | 3186 | 251 | 217 |
| ja-no-mixed-period | 2647 | 4 | 46 |
| no-doubled-joshi | 2036 | 24 | 8 |
| no-exclamation-question-mark | 866 | 6 | 1 |
| ja-no-weak-phrase | 371 | 2 | 0 |
| max-ten | 207 | 5 | 2 |
| no-doubled-conjunction | 120 | 0 | 2 |
| max-kanji-continuous-len | 92 | 0 | 0 |
| max-comma | 26 | 17 | 17 |
| no-doubled-conjunctive-particle-ga | 4 | 2 | 2 |
| no-zero-width-spaces | 4 | 0 | 0 |
| no-dropping-the-ra | 2 | 0 | 0 |
| **Total** | **15575** | **332** | **391** |

issen reproduces **97.9%** of what textlint reports on the rules it implements,
and adds findings at a rate of 2.5%. The six unimplemented rules account for a
further 2189 textlint findings, which issen is silent on by design.

The same files measured against textlint 15.8.0 with preset 12.0.2 gave 15449
same, 335 missed and 517 added: also 97.9%, with 3.3% added. issen did not
change between the two runs, so the difference is all on textlint's side. The
main causes are under [Fixed upstream](#fixed-upstream-since-preset-1202).

Both tools processed all 950 files without error.

## Parity is asserted on the offset, not on line and column

An offset is the same number in both tools whatever their column arithmetic
does, so `tests/compat.rs` and the table above compare offsets.

With the versions measured here the distinction makes no difference: every one
of the 15575 findings that agree on the offset agrees on line and column too.
Before preset 12.1.0 it did, because textlint's `sentence-length` printed a
column that was not a position in any line. If you diff the two tools against an
older preset, compare `index`, not `column`.

## Known differences

### Positions are in UTF-16 code units, throughout

textlint runs on JavaScript strings, so it measures in UTF-16 code units. Every
issen offset is a UTF-16 offset, with no exceptions. Several textlint rules do
not hold to that, and the two tools then disagree on documents containing a
character outside the Basic Multilingual Plane — an emoji, or a kanji such as
`𠮷`.

Five rules that take their index from the morpheme stream count **code
points**, so each non-BMP character ahead of a finding moves textlint's index
one unit early. On `𠮷この設定は、値を、検証して、適用して、保存します。`
textlint reports `max-ten` at index 19 and issen at 20, which is where the 4th
`、` actually starts. How far back a character counts depends on the rule:

- within the same sentence: `max-ten`, `no-doubled-joshi`,
  `no-doubled-conjunctive-particle-ga`
- anywhere earlier in the same paragraph: `ja-no-weak-phrase`,
  `no-dropping-the-ra`

In the corpus this costs nothing: none of the 33 findings of these rules that
issen misses has such a character earlier in its paragraph.

The `range` of `ja-no-mixed-period` can end mid-character. On `多くの人がハグに応じています。🤗🤗🤗`
both tools anchor at index 19, the last emoji, but textlint's range is
`[19, 20]`, the high surrogate alone, where issen's is `[19, 21]`, the whole
emoji.

### The Markdown parsers disagree

issen parses with pulldown-cmark, which follows CommonMark. textlint's parser
does not in at least one place:

- **Inline HTML and autolinks.** A paragraph ending in `</sub>` or a bare email
  address ends in an HTML or link node for textlint, which skips it, and in
  plain text for issen, which checks it.

This is parser-level and is not going to be reconciled without replacing one of
the two parsers.

### `no-mix-dearu-desumasu` reads list items as raw Markdown

textlint hands the analyser the raw source of a list item, bullet and link
syntax included, rather than its text. A clause that ends a list item in issen's
view is followed by `](https://…)` there, and the analyser stops at a noun
inside the URL instead of at the clause end, so the sentence is never counted.
On

```markdown
* [Istioなどのサービスメッシュを使用してPodに証明書を提供します](https://istio.io/x)
```

issen reports a ですます in a list, and textlint does not. All 96 extra findings
for this rule are inside list items, and 86 of those items contain inline markup.

### Anchors within a finding

Some rules detect the same thing and point at a different character in it.
Offsets differ; the finding does not.

- `sentence-length`: when a sentence opens with inline markup, textlint anchors
  at the markup, issen at the first character of text. 192 of the 251 misses
  and 193 of the 217 extras are this, on the same line as the corresponding
  finding from the other tool.
- `max-comma`: 14 of 17 in each direction, likewise.

### Messages

Message text is not part of the compatibility claim. `ja-no-mixed-period` in
preset 13.0.0 appends a 理由/修正/例 explanation that issen does not reproduce.

### Fixed upstream since preset 12.0.2

Differences an earlier version of this page described, for anyone comparing
against an older textlint:

- **List item boundaries** (textlint 16). textlint 15's parser ended a list item
  too early: for `- foo` followed by `bar` on the next line it returned a `List`
  and a separate `Paragraph`, where CommonMark and textlint 16 see one list
  item. `no-mix-dearu-desumasu` judges body text and list items separately, so
  the two tools put the same sentence in different buckets. Its extra findings
  fell from 192 to 96.
- **The `sentence-length` column** (`sentence-splitter` 5.1.0, preset 12.1.0).
  The column was the offset minus the number of preceding lines. Comparing on
  `(rule, line, column)` reported 2497 mismatches for that rule, none of them
  real.
- **The `ja-no-mixed-period` index after a non-BMP character**
  (`ja-no-mixed-period` 4.0.0, preset 13.0.0). On `𠮷これは見出しです.` preset
  12.0.2 reported index 9; 13.0.0 reports 10, as issen does.

## Reproducing this

`tests/textlint/` holds a pinned textlint — 16.2.6 with preset 13.0.0 — and
`regenerate.sh`, which rebuilds the fixtures that `tests/compat.rs` checks
against. Regenerating moves the compatibility target: read the resulting diff,
because every changed line is either a behaviour change in textlint or one issen
has to follow. The corpus counts on this page were taken with the same pins, over
every Markdown file under the paths and commits listed above.
