# apograph

Convert a LaTeX paper into an Obsidian markdown note that keeps the numbers the paper prints: theorem and lemma numbers, equation numbers, figure and table numbers, section numbers, cross-references and citations.

An apograph is a copy of a manuscript taken from the original.

Status: design stage. Nothing is implemented yet, the work is tracked in the epic issue. Start with [docs/diagnosis.md](docs/diagnosis.md) for why the obvious approach fails, and [docs/architecture.md](docs/architecture.md) for the pipeline this project is building.

## The problem

A LaTeX number is the output of compiling the document, not a property of its source. Theorem, equation, figure and section numbers depend on the document class, the packages loaded and the counters declared in the preamble. A regex pass over `.tex` has to guess every one of those rules.

On five papers it was not written for, such a pass got 52 of 162 labels right, and reported almost nothing about the rest: a label with the wrong number counts as resolved. See [docs/diagnosis.md](docs/diagnosis.md) for the measurements, the seven broken assumptions and the test papers.

## The approach

Let each tool do the part it is already good at.

1. Flatten the source to one `.tex` file (`latexpand`).
2. Add labels to numbered items that have none.
3. Compile with `pdflatex`, twice. LaTeX writes one `\newlabel{key}{{number}{page}{}{counter}{}}` line per label to the `.aux`.
4. Convert the same labelled source with `pandoc`.
5. Run a Lua filter that reads the `.aux` numbers into the pandoc document tree, and stops on any reference that LaTeX resolved and it could not.

The pipeline diagram, stage contracts and module boundaries are in [docs/architecture.md](docs/architecture.md).

## Dependencies

- TeX Live 2025: `pdflatex`, `latexpand`
- Poppler: `pdftoppm`, `pdftotext`
- pandoc 3.12 or newer
- Python 3.11 or newer, standard library only

## Documents

| Document | Contents |
|---|---|
| [docs/diagnosis.md](docs/diagnosis.md) | Why the regex pre-pass failed: measurements, root causes, test papers |
| [docs/architecture.md](docs/architecture.md) | Pipeline design, stage contracts, diagrams, module layout |
| [docs/verification.md](docs/verification.md) | How to check the numbers in a finished note against the PDF |

## Non-goals

- Replacing pandoc. Pandoc already handles theorem environments declared with `\newtheorem`, `\cite` with prefix and suffix, and preamble macro expansion.
- `pandoc-crossref`. A second source of numbers on top of the `.aux` solves the same problem twice.
- Baking the reference list into the note. The Obsidian convention is `[@key]` plus a `bibliography:` field in frontmatter, rendered by the citeproc plugin.
- Papers that only exist as PDFs. There is no source to compile, so there is no `.aux`.

## License

MIT, see [LICENSE](LICENSE).
