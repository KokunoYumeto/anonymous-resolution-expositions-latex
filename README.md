# LaTeX of the expositions of the anonymous Lean proof of resolution of singularities

On 6 December 2026 Bhargav Bhatt and János Kollár posted, at https://www.math.ias.edu/~bhatt/resolutions/index.html, an anonymous
Lean proof of resolution of singularities and semistable reduction in positive and mixed characteristic (about 4.5 million lines in
38,409 files). The proof came with PDF expositions, which an LLM wrote from the Lean code. Bhatt and Kollár make no mathematical
claim of their own and do not vouch for the expositions. Only the PDFs were published.

The page was revised after 6 December: the five expositions of 6 December were revised on 7 December, and four expositions were
added on 8 December. This repository holds editable LaTeX, and PDFs compiled from it, for the PDFs as they stood on the dates in
their names.

| LaTeX | Compiled PDF (from this LaTeX) | Original PDF on Bhatt's page | Posted | Pages |
|---|---|---|---|---:|
| [`tex/overview.tex`](tex/overview.tex) | [`tex/overview.pdf`](tex/overview.pdf) | `overview.pdf` | 6 Dec | 105 |
| [`tex/res-local-uniformization.tex`](tex/res-local-uniformization.tex) | [`tex/res-local-uniformization.pdf`](tex/res-local-uniformization.pdf) | `res-local-uniformization.pdf` | 6 Dec | 52 |
| [`tex/res-varieties.tex`](tex/res-varieties.tex) | [`tex/res-varieties.pdf`](tex/res-varieties.pdf) | `res-varieties.pdf` | 6 Dec | 158 |
| [`tex/res-quasi-excellent.tex`](tex/res-quasi-excellent.tex) | [`tex/res-quasi-excellent.pdf`](tex/res-quasi-excellent.pdf) | `res-quasi-excellent.pdf` | 6 Dec | 36 |
| [`tex/res-F-finite.tex`](tex/res-F-finite.tex) | [`tex/res-F-finite.pdf`](tex/res-F-finite.pdf) | `res-F-finite.pdf` | 6 Dec | 116 |
| [`tex/res-F-finite-2026-12-07.tex`](tex/res-F-finite-2026-12-07.tex) | [`tex/res-F-finite-2026-12-07.pdf`](tex/res-F-finite-2026-12-07.pdf) | `res-F-finite-2026-12-07.pdf` | 7 Dec | 116 |
| [`tex/res-mixed-characteristic-2026-12-08.tex`](tex/res-mixed-characteristic-2026-12-08.tex) | [`tex/res-mixed-characteristic-2026-12-08.pdf`](tex/res-mixed-characteristic-2026-12-08.pdf) | `res-mixed-characteristic-2026-12-08.pdf` | 8 Dec | 147 |
| [`tex/res-semistable-reduction-2026-12-08.tex`](tex/res-semistable-reduction-2026-12-08.tex) | [`tex/res-semistable-reduction-2026-12-08.pdf`](tex/res-semistable-reduction-2026-12-08.pdf) | `res-semistable-reduction-2026-12-08.pdf` | 8 Dec | 70 |
| [`tex/res-large-characteristic-2026-12-08.tex`](tex/res-large-characteristic-2026-12-08.tex) | [`tex/res-large-characteristic-2026-12-08.pdf`](tex/res-large-characteristic-2026-12-08.pdf) | `res-large-characteristic-2026-12-08.pdf` | 8 Dec | 44 |
| [`tex/res-foliations-2026-12-08.tex`](tex/res-foliations-2026-12-08.tex) | [`tex/res-foliations-2026-12-08.pdf`](tex/res-foliations-2026-12-08.pdf) | `res-foliations-2026-12-08.pdf` | 8 Dec | 37 |

The four expositions of 8 December are *Log principalization in mixed characteristic over complete local rings with F-finite residue
field* (a new version of the mixed-characteristic exposition), *Semistable reduction over discrete valuation rings and curves*,
*Resolution in large characteristic* and *Reduction of singularities of foliations in characteristic zero*. In the 7 December
revision of the F-finite exposition, pages 1, 5, 7, 13 and 116 differ from the 6 December PDF; the other 111 pages are the same, and
their LaTeX is that of `res-F-finite.tex`. The 7 December revisions of the overview and of the local-uniformization, varieties and
quasi-excellent expositions are not yet transcribed here.

## Related work

- **Human-readable proofs of the mechanisms left to the Lean:** see [`resolution-of-singularities-workbench` (WB-0165 v0.2)](https://github.com/KokunoYumeto/resolution-of-singularities-workbench/tree/main/work/WB-0165/v0.2), which holds the 1,496-page working volume, 17 standalone topic/in-progress partial PDFs, 28 component PDFs, and 4 cross-model proof packs.

## How it was made

- **Transcription:** Claude Opus 5.5 (Anthropic) at effort high, over the Message Batches API, one request per page: the 467 pages of
  the five 6 December PDFs on 8 December 2026, and on 10 December the 298 pages of the four 8 December PDFs with the five changed pages
  of the 7 December F-finite PDF. Each request held the page as a one-page PDF with the text layers of the neighbouring pages.
- **Joining:** the pages were joined in order. Where two pages disagreed about which environments were open, the break was repaired:
  seven breaks in the files of 8 December and six in those of 10 December. Each repair moves, adds or replaces the end of a list,
  statement, table or proof at the break (twice an end-of-proof box printed after text without a "Proof." heading, set as `\qed`),
  and no text was changed.
- **Checks:**
  - Each file compiles with pdfLaTeX without errors; the files of 10 December also without a line running more than 2pt into the
    margin.
  - For every page, the words of the PDF's text layer were looked up in the LaTeX of that page ([`notes/WORD_CHECK.tsv`](notes/WORD_CHECK.tsv)
    for the files of 8 December, [`notes/WORD_CHECK_20261210.tsv`](notes/WORD_CHECK_20261210.tsv) for those of 10 December). On
    average 97.8% and 98.6% of a page's words are found, and no page is below 90%. The rest are running heads, which are left out on
    purpose, and words the text layer splits differently.
- **Notes:** [`notes/`](notes/) lists, per page, the misprints kept as printed, the symbols the page image left in doubt, and the
  layout choices.

The transcription has not been compared with the PDFs by a person. Where it matters, check a passage against the PDF page that
`\SourcePage{N}` names.

## Conventions

- `\SourcePage{N}` marks the start of page N of the PDF.
- `\begin{Printed}{Kind}{number}{title}` holds a statement or block with its kind and number exactly as printed.
- Headings are `\Section`, `\Subsection` and `\Subsubsection`, with the printed number as the first argument.
- Cross-references and citations are the printed text, not `\ref` or `\cite`.
- Lean names are in `\texttt`.

## Rights

The expositions were written by an LLM and published anonymously. This transcription was made by AI. Neither has a human author, and
in our understanding neither is protected by copyright. Where any right of ours exists in the transcription, it is dedicated to the
public domain under CC0 1.0 ([`LICENSE`](LICENSE)). If you hold rights in this material and object to its publication here, please
open an issue and we will take it down.
