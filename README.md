# bidama-maakuappu

maakuappu (マークアップ): markup — XML as data: documents parsed by the runtime's `xml_parse` (quick-xml) into element maps `{name, attributes, children, text}` and rendered back escaped by `xml_render`; children, child, descendants, attributes, text and element-name paths, the queries a reader of a scanner export (nmap `-oX`, Burp issues) asks; DTD entities never expanded or fetched (`:xml_refused`), a document that is not well-formed raises `:xml_malformed`

maakuappu (マークアップ): a blue bidama: markup — XML as data

## Use

In a project's Bluefile:

```
source("bidama-maakuappu", "github:pleme-io/bidama-maakuappu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("maakuappu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/maakuappu/maakuappu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/maakuappu` with its history.
