# Architecture

Each step is owned by the tool that already does it well: TeX Live flattens and compiles, pandoc parses, a Lua filter rewrites the tree, and a thin Python driver holds the steps together. The reasoning behind this split is in [diagnosis.md](diagnosis.md).

## Architecture overview

### Data flow

```plantuml
@startuml
title apograph data flow

rectangle "Paper source\nmain.tex + \\input files, .sty/.cls, figures" as SRC
rectangle "STAGE_FLATTEN\nlatexpand" as FLAT
rectangle "STAGE_LABEL\nadd temporary labels to\nunlabelled numbered items" as LABEL
rectangle "STAGE_COMPILE\npdflatex, run twice" as TEX
rectangle "STAGE_PARSE\npandoc" as PANDOC
rectangle "STAGE_FILTER\nLua filter" as LUA
rectangle "STAGE_POST\npostprocess" as POST
rectangle "Obsidian note" as NOTE

file "build/flat.tex" as FLAT_TEX
file "build/flat.aux" as AUX
file "numbers.json" as NUMS

SRC --> FLAT
FLAT --> FLAT_TEX
FLAT_TEX --> LABEL
LABEL --> TEX
FLAT_TEX --> PANDOC
TEX --> AUX
AUX --> LUA
PANDOC --> LUA : pandoc AST
NUMS --> POST
LUA --> POST
POST --> NOTE
@enduml
```

The `.aux` is the only source of numbers. Pandoc's own sequential numbers are never trusted; they are overwritten or the run stops.

### Component boundaries

```plantuml
@startuml
title apograph components

package "apograph (Python, stdlib only)" as PY {
  component "cli" as CLI
  component "flatten" as FLATTEN
  component "label" as LABEL
  component "compile" as COMPILE
  component "aux_reader" as AUXREADER
  component "postprocess" as POST
  component "bibextract" as BIB
}

package "External tools" as EXT {
  component "latexpand" as LATEXPAND
  component "pdflatex" as PDFLATEX
  component "pdftoppm" as PDFTOPPM
  component "pandoc" as PANDOC
}

file "lua/apograph.lua\n(filter: numbers, divs, spans,\nheadings, links)" as LUA

CLI --> FLATTEN
CLI --> LABEL
CLI --> COMPILE
CLI --> BIB
FLATTEN --> LATEXPAND
LABEL --> FLATTEN
COMPILE --> PDFLATEX
COMPILE --> PDFTOPPM
CLI --> PANDOC
PANDOC --> LUA
CLI --> AUXREADER
AUXREADER --> LUA
CLI --> POST
@enduml
```

`lua/apograph.lua` is the only part that sees the pandoc document tree. Everything before it is file-to-file. Keeping the tree rewrite in Lua means pandoc does the parsing and nothing outside pandoc re-implements a LaTeX reader.

### Stage contracts

| Stage | Input | Output | Fails when |
|---|---|---|---|
| `STAGE_FLATTEN` | main `.tex` path | one `.tex` file | `latexpand` exits non-zero |
| `STAGE_LABEL` | flattened `.tex` | flattened `.tex` plus labels | an already labelled environment would get a second `\label` (`amsmath` rejects it) |
| `STAGE_COMPILE` | flattened `.tex` | `.aux`, `.pdf` | no `.aux` is written at all |
| `STAGE_AUX` | `.aux` | `{key: number}` map | a key appears twice (last one wins, warn) |
| `STAGE_PARSE` | flattened `.tex` | pandoc AST | pandoc exits non-zero |
| `STAGE_FILTER` | AST plus the number map | AST | a reference has no number, a theorem div cannot be matched to a number |
| `STAGE_POST` | markdown | markdown | an inline `$` is unbalanced |

`pdflatex` is expected to exit non-zero on papers with missing commands or fonts. That is not a failure as long as `build/flat.aux` exists and holds the labels; the driver checks the `.aux`, not the exit code.

### Error policy

- A reference with no number in the `.aux` stops the run. This is the whole point of the rewrite: the old pass counted wrong numbers as resolved and reported `unresolved 0` on papers with 60 wrong labels.
- A compile that produces no `.aux` stops the run with the tail of the log.
- Duplicate labels in the `.aux` warn and take the last one, which is what LaTeX does.
- `.aux` values that carry markup (`\mbox {II-B}`) are stripped, and the strip is logged so a wrong strip is visible.

## Module layout

```
bin/apograph                  CLI entry, one subcommand: convert
src/apograph/
  cli.py                      argument parsing, stage wiring
  flatten.py                  latexpand wrapper
  label.py                    temporary label insertion
  compile.py                  pdflatex, picture rendering with standalone + pdftoppm
  aux.py                      .aux -> {key: number}
  postprocess.py              display math blocks, frontmatter, checks
  bibextract.py               thebibliography -> BibTeX
lua/apograph.lua              pandoc filter
tests/
  fixtures/                   the five papers from the diagnosis, plus a small synthetic paper
  test_aux.py                 .aux parser against real .aux files
  test_pipeline.py            end to end on the synthetic paper
```

No plugin system, no config file, no abstract stage interface until a second pipeline needs one.

## Known limits

- The paper has to compile far enough to write the `.aux`. It does not have to compile cleanly: Flash Boys 2.0 hit 155 undefined-command errors and still produced its labels.
- The `.aux` lists only labelled items. Temporary labels cover referenced but unlabelled items in the tested cases; unlabelled rows of `align` are untested.
- `\input` is resolved by `latexpand`, not by this project. Documents assembled by a custom build script still need their own flatten step.
- Figures drawn with `\begin{picture}` need `standalone` plus the paper's own preamble, carried by `compile.py`.
- Papers that define the same label twice get LaTeX's last definition. See `eq:V_max_uniswap_v2` in Cross-Rollup MEV.
