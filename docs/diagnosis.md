# Diagnosis: why a regex numbering pre-pass fails

The earlier pipeline worked out theorem, equation and figure numbers by imitating LaTeX's counters with a regex over the source. On five papers it was not written for, it got 52 of 162 labels right, and it gave almost no warning about the rest. Extending the regex will not fix this, because the numbers depend on the document class, packages and preamble. The fix is to compile the paper and read the numbers from LaTeX's own `.aux` file, leaving the parsing to pandoc.

## 1. Symptom

The numbering pass searched for a fixed list of tokens and kept its own counters:

```python
tokens = re.compile(
    r"\\section\*?\{|\\subsection\*?\{|\\subsubsection\*?\{"
    r"|\\begin\{(?:%s)\}|\\end\{(?:%s)\}" % (THMENV, THMENV)
    + r"|\\begin\{equation\}|\\end\{equation\}"
    r"|\\begin\{(?:align|gather)\}|\\end\{(?:align|gather)\}"
    r"|\\begin\{figure\}|\\end\{figure\}"
    r"|\\label\{[^}]*\}|\\appendix\b"
)
```

Anything not on the list is invisible to it. The second paper put through the pipeline, *On the Theoretical Limitations of Embedding-Based Retrieval*, already needed a forked copy. The fork added `table`, `figure*`, `wrapfigure`, more theorem names, `\cref`, and different counter rules.

## 2. Evidence

Each paper was compiled with `pdflatex`, and the script's label numbers were compared with those in the `.aux` file. The two papers split across `\input` files were flattened with `latexpand` first, since the main script does not follow `\input`.

| Paper | Class | Labels | Correct | Wrong | Missing | "Unresolved" reported |
|---|---|---|---|---|---|---|
| RAGU, arXiv:[2607.11683](https://arxiv.org/abs/2607.11683) | `article` | 27 | 18 | 9 | 0 | 0 |
| What is Entropy? (Baez, 2024, arXiv:[2409.09232](https://arxiv.org/abs/2409.09232)) | `book` | 11 | 0 | 0 | 11 | 9 |
| Proposer-Builder Separation (Heimbach et al., 2023, arXiv:[2305.19037](https://arxiv.org/abs/2305.19037)) | `acmart` | 40 | 14 | 26 | 0 | 0 |
| Flash Boys 2.0 (Daian et al., 2019, arXiv:[1904.05234](https://arxiv.org/abs/1904.05234)) | `IEEEtran` | 42 | 3 | 39 | 0 | 2 |
| Cross-Rollup MEV (Gogol et al., 2024, arXiv:[2406.02172](https://arxiv.org/abs/2406.02172)) | `llncs` | 42 | 17 | 25 | 0 | 0 |
| **Total** | | **162** | **52** | **99** | **11** | |

Labels that packages generate for themselves (`TotPages`, `sub@...`) are excluded.

The forked script does better, with 98 correct, 53 wrong and 11 missing, but it still gets a third of the labels wrong. It also assumes every figure is a PDF, so it crashed on PNG figures in four of the five papers.

The failure is silent: the script only reports references with no number at all. A label with the wrong number counts as resolved, so three papers with 60 wrong labels between them reported `unresolved 0`.

## 3. Root cause

A LaTeX number is the result of running the document, not something written in its source. The script has to guess every rule that produces it, and each paper broke a different guess:

| What the script assumes | What breaks it | Example (script / LaTeX) |
|---|---|---|
| Labels sit in an environment it knows | `table` is not listed, so a table's label takes the number of the enclosing section | `tab:gen_medical`: 3.1 / 1 |
| Every figure is a plain `figure` | `figure*` is skipped, and every later figure is off by one or more | `fig:ritchie_kg`: 2 / 4 |
| Figures have no parts | `subfigure` labels take the parent's number | `fig:heatmap_price`: 4 / 4a |
| Theorem names come from a list of six | `\newtheorem{puzzle}` and `\newtheorem{observation}` are unknown | `obs:obs1`: 6.3 / 1 |
| All theorem types share one counter | The preamble gives each type its own | `lem:nash`: 2 / 1 |
| Sections are numbered 1, 2, 3 | `IEEEtran` uses Roman numerals and letters | `sec:prevalence`: 4 / IV |
| All the source is typeset | Equations inside `\begin{comment}` are still counted | `eq:cost`: 14 / 12 |

The first two cause most of the figure and table errors. The rest cannot be settled by adding tokens, because the answer is in the class file or the preamble. A better parser such as `pylatexenc` or `TexSoup` would not help either: it yields a cleaner syntax tree, but still no numbers.

## 4. Recommended fix

Let each tool do the part it is already good at. The diagram and stage contracts live in [architecture.md](architecture.md).

LaTeX writes one line per label, for example `\newlabel{c1}{{1.2}{1}{}{thm.1.2}{}}`, where `1.2` is the printed number and `thm.1.2` shows the counter. In a small test file this was right for custom theorems with shared and separate counters, `multline`, `subequations`, `\tag`, tables and appendices, with no special cases.

Changes to make:

- Delete the `tokens` regex, the counter loop and the `PER_SECTION` guess.
- Resolve references, theorem numbers and figure numbers in the Lua filter. Pandoc already recognises environments declared with `\newtheorem`.
- Keep the `picture` rendering, and a small amount of regex inside equations, which pandoc passes through as raw LaTeX.
- Replace `flatten.py`'s `\input` handling with `latexpand`, which ships with TeX Live.
- Fail loudly: stop if any reference has no number in the `.aux`.

### Known limits

- The paper has to compile far enough to write the `.aux`. It does not have to compile cleanly: Flash Boys 2.0 hit 155 undefined-command errors here and still produced its labels.
- The `.aux` lists only labelled items. Adding a temporary label worked for one theorem and one equation in the test file. Unlabelled rows of `align` are untested. An `equation` that already has a label must be skipped, because `amsmath` rejects a second one.
- Some values contain markup that needs stripping, such as `\mbox {II-B}`.
- If a paper defines the same label twice, LaTeX uses the last one. Cross-Rollup MEV does this with `eq:V_max_uniswap_v2`.

## 5. Alternatives

| Option | For | Against |
|---|---|---|
| Keep extending the regex | No redesign | A new fork for each paper, and errors stay silent |
| [LaTeXML](https://math.nist.gov/~BMiller/LaTeXML/) | Handles numbering and structure together | Not installed here, and the cleanup would have to be rewritten for its output |
| arXiv's HTML version | Nothing to compile; all five test papers have one, generated by LaTeXML | Only for papers on arXiv, and its numbering was not checked here |

## 6. Reproducing the check

This measures the old script. It cannot be the acceptance test for the fix, because a script that reads the `.aux` would agree with it by construction. See [verification.md](verification.md) for the acceptance check and the comparison script used here.

Work on a copy of the paper's source, since compiling writes files next to it.

```sh
latexpand main.tex > flat.tex
pdflatex -no-shell-escape -interaction=nonstopmode flat.tex
pdflatex -no-shell-escape -interaction=nonstopmode flat.tex
python3 prep_latex.py flat.tex pre.tex nums.json img
python3 compare.py flat.aux nums.json
```

Measured with pandoc 3.9.0.1 and TeX Live 2025.
