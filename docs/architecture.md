# Architecture

Each step is owned by the tool that already does it well: TeX Live flattens and compiles, pandoc parses, a Lua filter rewrites the tree, and a thin Python driver holds the steps together. The reasoning behind this split is in [diagnosis.md](diagnosis.md).

## Architecture overview

### Data flow

```mermaid
flowchart TD
  SRC["Paper source<br>main.tex, inputs, .sty/.cls, figures, bibliography"] --> FLAT["STAGE_FLATTEN<br>latexpand"]
  FLAT -- "build/flat.tex" --> LABEL["STAGE_LABEL<br>label every numbered item that has none"]
  LABEL -- "build/labelled.tex" --> TEX["STAGE_COMPILE<br>pdflatex, run twice"]
  LABEL -- "build/labelled.tex" --> PARSE["STAGE_PARSE<br>pandoc"]
  TEX -- "build/labelled.aux" --> AUX["STAGE_AUX<br>.aux reader"]
  AUX -- "build/numbers.json" --> FILTER["STAGE_FILTER<br>Lua filter"]
  PARSE -- "pandoc AST" --> FILTER
  FLAT -- "figure sources" --> FIG["STAGE_FIGURES<br>render or copy to image directory"]
  SRC -- ".bib, .bbl or thebibliography" --> BIB["STAGE_BIB<br>BibTeX file"]
  FILTER -- "markdown" --> POST["STAGE_POST<br>display math, frontmatter, checks"]
  FIG -- "image files" --> POST
  BIB -- ".bib path" --> POST
  POST --> NOTE["Obsidian note"]
```

The `.aux` is the only source of numbers. Pandoc's own sequential numbers are never trusted; they are overwritten or the run stops. The labelled source goes to both `pdflatex` and pandoc, because the filter matches items to numbers by label.

### Component boundaries

```mermaid
flowchart LR
  subgraph PY["apograph (Python, stdlib only)"]
    CLI["cli"]
    FLATTEN["flatten"]
    LABEL["label"]
    COMPILE["compile"]
    AUXR["aux_reader"]
    PARSE["parse"]
    FIGURES["figures"]
    BIB["bibextract"]
    POST["postprocess"]
  end
  subgraph EXT["External tools"]
    LATEXPAND["latexpand"]
    PDFLATEX["pdflatex"]
    PDFTOPPM["pdftoppm"]
    PANDOC["pandoc"]
  end
  LUA["lua/apograph.lua<br>numbers, divs, spans,<br>headings, links, figures"]
  CLI --> FLATTEN & LABEL & COMPILE & AUXR & PARSE & FIGURES & BIB & POST
  FLATTEN --> LATEXPAND
  COMPILE --> PDFLATEX
  FIGURES --> PDFLATEX & PDFTOPPM
  PARSE --> PANDOC
  PANDOC --> LUA
```

`lua/apograph.lua` is the only part that sees the pandoc document tree. Everything before it is file-to-file. Keeping the tree rewrite in Lua means pandoc does the parsing and nothing outside pandoc re-implements a LaTeX reader.

### Stage contracts

| Stage | Input | Output | Fails when |
|---|---|---|---|
| `STAGE_FLATTEN` | main `.tex` path | `flat.tex` | `latexpand` exits non-zero |
| `STAGE_LABEL` | `flat.tex` | `labelled.tex`, with a label on every numbered item | an equation or row would get a second `\label` (`amsmath` rejects it) |
| `STAGE_COMPILE` | `labelled.tex` | `labelled.aux`, `.pdf` | the `.aux` is missing or incomplete |
| `STAGE_AUX` | `labelled.aux` | `numbers.json`: key, number and counter for every occurrence, in order | no labels can be read (a duplicate key only warns) |
| `STAGE_PARSE` | `labelled.tex` | pandoc AST | pandoc exits non-zero |
| `STAGE_FILTER` | AST plus `numbers.json` | markdown | LaTeX resolved a reference and the filter cannot, or a numbered item has no number |
| `STAGE_FIGURES` | `flat.tex`, figure files | image files | a figure cannot be found or rendered |
| `STAGE_BIB` | `.bib`, `.bbl` or inline `thebibliography` | `.bib` | never; a paper without any of these warns |
| `STAGE_POST` | markdown, image files, `.bib` path | Obsidian note | an inline `$` is unbalanced |

`pdflatex` is expected to exit non-zero on papers with missing commands or fonts, so the driver checks the `.aux`, not the exit code. The file existing is not enough: a compile that ends early can exit 0 and leave an `.aux` with labels missing. A complete one ends with the `\@abspage@last` line, as it does for all five test papers.

`STAGE_PARSE` works around one pandoc limit. Pandoc 3.12.1 stops on a `\newtcolorbox` declaration after `\begin{document}`, which Flash Boys 2.0 has, so the driver moves such declarations into the preamble of pandoc's copy and logs it.

### Error policy

- A reference that LaTeX resolved and apograph did not stops the run. This is the whole point of the rewrite: the old pass counted wrong numbers as resolved and reported `unresolved 0` on papers with 60 wrong labels.
- A reference that LaTeX itself reports as undefined is written as `??`, as in the PDF, with a warning and an entry in the run summary.
- A compile that produces no `.aux`, or an incomplete one, stops the run with the tail of the log.
- Duplicate labels in the `.aux` warn. References take the last one, which is what LaTeX does, but each item prints its own number.
- `.aux` values that carry markup (`\mbox {II-B}`) are stripped, and the strip is logged so a wrong strip is visible.

## Module layout

```
bin/apograph                  CLI entry, one subcommand: convert
src/apograph/
  cli.py                      argument parsing, stage wiring
  flatten.py                  latexpand wrapper
  label.py                    temporary label insertion
  compile.py                  pdflatex, .aux completeness check
  aux_reader.py               .aux -> numbers.json
  parse.py                    pandoc call, \newtcolorbox workaround
  figures.py                  PDF/EPS conversion, TikZ and picture rendering
  postprocess.py              display math blocks, frontmatter, checks
  bibextract.py               thebibliography -> BibTeX
lua/apograph.lua              pandoc filter
tests/
  fixtures/                   a small synthetic paper
  fetch_papers                downloads the five papers from the diagnosis
  test_aux_reader.py          .aux parser against real .aux files
  test_pipeline.py            end to end on the synthetic paper
```

The five papers are downloaded rather than committed: two are under arXiv's non-exclusive licence, which does not let us redistribute them.

No plugin system, no config file, no abstract stage interface until a second pipeline needs one.

## Known limits

- The paper has to compile far enough to write the `.aux`. It does not have to compile cleanly: Flash Boys 2.0 hit 155 undefined-command errors and still produced its labels.
- The `.aux` lists only labelled items, so unlabelled ones get temporary labels. This worked in small tests for theorems, equations, headings and the rows of `align`, but has not been run on a full paper.
- Pandoc names only the theorem environments declared with `\newtheorem` in the source. One defined by the class, such as `lemma` in `llncs`, arrives with no name or number.
- `\input` is resolved by `latexpand`, not by this project. Documents assembled by a custom build script still need their own flatten step.
- Figures drawn with TikZ or `\begin{picture}` need `standalone` plus the paper's own preamble, carried by `figures.py`. Pandoc drops TikZ drawings without a warning.
- References to a label that a paper defines twice get LaTeX's last definition. See `eq:V_max_uniswap_v2` in Cross-Rollup MEV.
