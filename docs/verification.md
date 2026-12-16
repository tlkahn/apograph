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

Numbers in the finished note are compared with the numbers in the PDF, which is what a reader sees. Extract them with `pdftotext` and diff:

```sh
pdftotext paper.pdf - | grep -E '^\([0-9A-B]+\.[0-9]+\)$'   # equation numbers
pdftotext paper.pdf - | grep -E '^(Theorem|Lemma|Definition|Proposition|Corollary) [0-9A-Z]' 
pdftotext paper.pdf - | grep -E '^(Figure|Table) [0-9]+'
```

That diff is what caught the `align`/`gather` row bug and the `\appendix` lettering in the old pipeline.

## 3. Checks before calling a note done

```sh
grep -c '^\$\$' note.md                     # display math blocks
grep -n '\\begin{\|\\end{\|\\ref\|\\label\|{#\|reference-type' note.md
grep -o '^#\+ ' note.md | sort | uniq -c    # heading level distribution
grep -o '\[@[A-Za-z]*' note.md | sort -u    # every key must be in the .bib
```

Plus: an even number of `$` outside display math (odd means one inline math lost its partner), and no `?` placeholders from unresolved references.

## Test papers

The five papers used in the diagnosis are the regression set. Their classes and the failures they expose:

| Paper | Class | Exposes |
|---|---|---|
| RAGU (arXiv:2607.11683) | `article` | tables and figure numbering, PNG figures |
| What is Entropy? (arXiv:2409.09232) | `book` | `\input` files, `book`-class counters |
| Proposer-Builder Separation (arXiv:2305.19037) | `acmart` | ACM theorem environments, `figure*`, subfigures |
| Flash Boys 2.0 (arXiv:1904.05234) | `IEEEtran` | Roman section numbers, missing packages, high error count |
| Cross-Rollup MEV (arXiv:2406.02172) | `llncs` | `llncs` counters, duplicate labels |

Measured with pandoc 3.9.0.1 and TeX Live 2025.
