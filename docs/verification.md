# Verification

Two different checks, for two different things.

## 1. Measuring a candidate numbering pass

This compares a pass's label numbers with the compiled `.aux`. Useful for measuring a pass, and it is how the numbers in [diagnosis.md](diagnosis.md) were produced. It cannot be the acceptance test for `apograph`, because a pass that reads the `.aux` agrees with it by construction.

Work on a copy of the paper's source, since compiling writes files next to it.

```sh
latexpand main.tex > flat.tex
pdflatex -no-shell-escape -interaction=nonstopmode flat.tex
pdflatex -no-shell-escape -interaction=nonstopmode flat.tex
python3 compare.py flat.aux numbers.json
```

`compare.py`, reads a `.aux` and a `{"label_num": {...}}` JSON map:

```python
import json, re, sys

aux = {}
for m in re.finditer(r"\\newlabel\{([^}]*)\}\{\{((?:[^{}]|\{[^{}]*\})*)\}",
                     open(sys.argv[1], errors="replace").read()):
    key, num = m.groups()
    if not (key.endswith("@cref") or key.startswith("sub@") or key == "TotPages"):
        aux[key] = num

mine = json.load(open(sys.argv[2]))["label_num"]
missing = [k for k in aux if k not in mine]
wrong = [(k, mine[k], aux[k]) for k in aux if k in mine and mine[k] != aux[k]]
print(f"{len(aux)} labels, {len(aux) - len(missing) - len(wrong)} correct, "
      f"{len(wrong)} wrong, {len(missing)} missing")
for row in wrong:
    print("%s: script %s, LaTeX %s" % row)
```

## 2. Acceptance check for a finished note

Numbers in the finished note are compared with the numbers in the PDF, which is what a reader sees. List the distinct numbers of each kind in both, then diff the lists:

```sh
pdftotext -raw paper.pdf paper.txt
grep -oE '^(Figure|Fig\.|Table|TABLE) ?[0-9IVX]+' paper.txt | sort -u          # floats
grep -oE '^(Theorem|Lemma|Observation|Puzzle) [0-9A-Z.]+' paper.txt | sort -u   # theorems: use the paper's own names
grep -oE '\([0-9A-Z.]*[0-9]+\)$' paper.txt | sort -u                           # equations
```

Read the differences by hand, since PDF text is not clean:

- The names depend on the class: `IEEEtran` and `llncs` print `Fig.`, and `IEEEtran` can print `TABLE II`.
- A caption or theorem that does not start a line, or an equation number that does not end one, is missed. Search the PDF before calling it a mismatch.
- The equation pattern also matches years in citations, such as `(2024)`.
- Subfigure letters are printed apart from the figure number, so `2a` needs a look at the PDF.

This checks numbered items. References are covered separately: each must carry the number of the item it points to, or `??` where the PDF prints `??`.

## 3. Checks before calling a note done

```sh
grep -c '^\$\$' note.md                     # display math blocks
grep -n '\\begin{\|\\end{\|\\ref\|\\label\|{#\|reference-type' note.md
grep -o '^#\+ ' note.md | sort | uniq -c    # heading level distribution
grep -oE '@[A-Za-z0-9][A-Za-z0-9_:.-]*' note.md | sort -u    # every key must be in the .bib
```

Plus: an even number of `$` outside display math (odd means one inline math lost its partner), and no `??` apart from the undefined references listed in the run summary.

## Test papers

The five papers used in the diagnosis are the regression set. Their classes and the failures they expose:

| Paper | Class | Exposes |
|---|---|---|
| RAGU (arXiv:2607.11683) | `article` | `figure*` and table numbering, PNG figures, no bibliography file in the source |
| What is Entropy? (arXiv:2409.09232) | `book` | a custom `puzzle` theorem type with 62 entries, no sectioning commands, TikZ, JPG figures |
| Proposer-Builder Separation (arXiv:2305.19037) | `acmart` | `figure*`, TikZ, a PNG figure among PDFs |
| Flash Boys 2.0 (arXiv:1904.05234) | `IEEEtran` | `\input` files, Roman section numbers, TikZ, high error count, a declaration pandoc rejects |
| Cross-Rollup MEV (arXiv:2406.02172) | `llncs` | `\input` files, numbered equations, subfigures, `comment` blocks, duplicate labels |

None of them uses `\begin{picture}`, so the synthetic paper has to cover it.

The label counts in [diagnosis.md](diagnosis.md) were measured with TeX Live 2025. Pandoc's behaviour was checked with 3.12.1.
