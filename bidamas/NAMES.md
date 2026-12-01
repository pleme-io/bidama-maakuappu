# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `maakuappu` | マークアップ | markup — XML as data: documents parsed by the runtime's `xml_parse` (quick-xml) into element maps `{name, attributes, children, text}` and rendered back escaped by `xml_render`; children, child, descendants, attributes, text and element-name paths, the queries a reader of a scanner export (nmap `-oX`, Burp issues) asks; DTD entities never expanded or fetched (`:xml_refused`), a document that is not well-formed raises `:xml_malformed` | 2026-10-28 | KEEP_WITH_NOTE | The katakana loanword a Japanese engineer uses for markup (マークアップ言語), written honestly like `nikkusu`, `deeta` and `kueri`; XML itself in katakana (エックスエムエル) is an acronym, not a word. Swept 2026-10-28 with `rg --no-ignore -w -i` over pleme-io, controls firing (`shikumi` 1785 files, `caixa` 138 repo dirs): `maakuappu`, `maakuapu` and マークアップ 0 files, 0 repo dirs, 0 design docs, 0 `keywords.tlisp` or `org.yaml` rows; `maaku` alone hits only vendored source maps. Rejected first: `fuda` (札, tag), one consonant from the verb graph's `fuka` space and a prefix of live `fudajiku`. Gloss sweep: no package glosses markup or XML; `jouka` (provisional) strips markup, it does not parse it. No `ma`-headed bidama in blue or makoto. First consumer: kensa's findings ingester `hakken`. |
