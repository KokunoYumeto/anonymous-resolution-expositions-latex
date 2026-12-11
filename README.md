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
| [`tex/overview-2026-12-07.tex`](tex/overview-2026-12-07.tex) | [`tex/overview-2026-12-07.pdf`](tex/overview-2026-12-07.pdf) | `overview-2026-12-07.pdf` | 7 Dec | 106 |
| [`tex/res-local-uniformization-2026-12-07.tex`](tex/res-local-uniformization-2026-12-07.tex) | [`tex/res-local-uniformization-2026-12-07.pdf`](tex/res-local-uniformization-2026-12-07.pdf) | `res-local-uniformization-2026-12-07.pdf` | 7 Dec | 52 |
| [`tex/res-varieties-2026-12-07.tex`](tex/res-varieties-2026-12-07.tex) | [`tex/res-varieties-2026-12-07.pdf`](tex/res-varieties-2026-12-07.pdf) | `res-varieties-2026-12-07.pdf` | 7 Dec | 158 |
| [`tex/res-quasi-excellent-2026-12-07.tex`](tex/res-quasi-excellent-2026-12-07.tex) | [`tex/res-quasi-excellent-2026-12-07.pdf`](tex/res-quasi-excellent-2026-12-07.pdf) | `res-quasi-excellent-2026-12-07.pdf` | 7 Dec | 36 |
| [`tex/res-F-finite-2026-12-07.tex`](tex/res-F-finite-2026-12-07.tex) | [`tex/res-F-finite-2026-12-07.pdf`](tex/res-F-finite-2026-12-07.pdf) | `res-F-finite-2026-12-07.pdf` | 7 Dec | 116 |
| [`tex/res-mixed-characteristic-2026-12-08.tex`](tex/res-mixed-characteristic-2026-12-08.tex) | [`tex/res-mixed-characteristic-2026-12-08.pdf`](tex/res-mixed-characteristic-2026-12-08.pdf) | `res-mixed-characteristic-2026-12-08.pdf` | 8 Dec | 147 |
| [`tex/res-semistable-reduction-2026-12-08.tex`](tex/res-semistable-reduction-2026-12-08.tex) | [`tex/res-semistable-reduction-2026-12-08.pdf`](tex/res-semistable-reduction-2026-12-08.pdf) | `res-semistable-reduction-2026-12-08.pdf` | 8 Dec | 70 |
| [`tex/res-large-characteristic-2026-12-08.tex`](tex/res-large-characteristic-2026-12-08.tex) | [`tex/res-large-characteristic-2026-12-08.pdf`](tex/res-large-characteristic-2026-12-08.pdf) | `res-large-characteristic-2026-12-08.pdf` | 8 Dec | 44 |
| [`tex/res-foliations-2026-12-08.tex`](tex/res-foliations-2026-12-08.tex) | [`tex/res-foliations-2026-12-08.pdf`](tex/res-foliations-2026-12-08.pdf) | `res-foliations-2026-12-08.pdf` | 8 Dec | 37 |

The four expositions of 8 December are *Log principalization in mixed characteristic over complete local rings with F-finite residue
field* (a new version of the mixed-characteristic exposition), *Semistable reduction over discrete valuation rings and curves*,
*Resolution in large characteristic* and *Reduction of singularities of foliations in characteristic zero*.

The pages of the 7 December revisions that differ from the 6 December PDFs:

| Exposition | Pages that differ |
|---|---|
| overview | 1, 2, 3, 7, 63, and 106 (new: the end of the references) |
| local uniformization | 1, 2, 3, 52 |
| varieties | 1, 4, 158 |
| quasi-excellent | 1–6, 17, 18, 30, 31, 32, 34, 35 |
| F-finite | 1, 2, 5, 6, 7, 13, 116 |

The other pages are the same in both PDFs, and their LaTeX is that of the 6 December file. An earlier version of this repository
(commit 14b6576) gave pages 1, 5, 7, 13 and 116 for the F-finite revision and carried the 6 December text on its pages 2 and 6;
`res-F-finite-2026-12-07.tex` now has the 7 December text on every page.

## Related work

- **Human-readable proofs of the mechanisms left to the Lean:** see [`resolution-of-singularities-workbench` (WB-0165 v0.4)](https://github.com/KokunoYumeto/resolution-of-singularities-workbench/tree/main/work/WB-0165/v0.4), a working monograph of 2,222 pages in six books (11 December 2026, workbench commit `21f07c03`). It comes with standalone PDFs of each book, a readers' guide, a register of definitions and conventions, and the nine expositions of this repository regrouped in three companion volumes. The earlier version, [v0.2](https://github.com/KokunoYumeto/resolution-of-singularities-workbench/tree/main/work/WB-0165/v0.2), holds the 1,496-page working volume, 17 standalone topic/in-progress partial PDFs, 28 component PDFs, and 4 cross-model proof packs.

## How it was made

- **Which pages differ:** the text layers of the 6 and 7 December PDFs were compared page by page, token by token; a page differs
  when the similarity is under 0.999.
- **Transcription:** Claude Opus 5.5 (Anthropic) at effort high, over the Message Batches API, one request per page: the 467 pages of
  the five 6 December PDFs on 8 December 2026; on 10 December the 298 pages of the four 8 December PDFs with five changed pages of the
  7 December F-finite PDF, and then the other 28 pages that differ in the 7 December revisions. Each request held the page as a
  one-page PDF with the text layers of the neighbouring pages.
- **Joining:** the pages were joined in order. Where two pages disagreed about which environments were open, the break was repaired:
  seven breaks in the files of 8 December and six in those of 10 December. Each repair moves, adds or replaces the end of a list,
  statement, table or proof at the break (twice an end-of-proof box printed after text without a "Proof." heading, set as `\qed`),
  and no text was changed.
- **Layout (10 December, all fourteen files):** long tables break across pages, a header row staying with the first row; tables and diagrams wider than the line are scaled to
  it; the one display wider than the line (in the overview) is set at 10.5pt; in tables, paragraph columns may hyphenate their first word, and file
  paths and Lean names may break after a slash or an underscore and before an inner capital. This is markup only: the words are the
  same.
- **Checks:**
  - Each file compiles with pdfLaTeX without errors, and nothing runs more than 2pt into the margin or off the foot of a page.
  - The letters of each compiled PDF's text layer were counted against those of the same LaTeX compiled before the layout pass:
    none is lost. The PDFs of the 6 and 7 December files now also show the rows of long tables that ran off the foot of the
    page in the earlier builds (in the varieties exposition about 8,700 letters).
  - For every page, the words of the PDF's text layer were looked up in the LaTeX of that page:
    [`notes/WORD_CHECK.tsv`](notes/WORD_CHECK.tsv) for the files of 6 December,
    [`notes/WORD_CHECK_20261210.tsv`](notes/WORD_CHECK_20261210.tsv) for those of 8 December, and
    [`notes/WORD_CHECK_7DEC_20261210.tsv`](notes/WORD_CHECK_7DEC_20261210.tsv) for the revisions of 7 December (the F-finite rows of
    `WORD_CHECK_20261210.tsv` are those of the earlier F-finite file). On average 97.8%, 98.6% and 97.8% of a page's words are
    found. Three pages are under 90% in the 6 December files and again in their revisions: pp. 25 and 38 of the overview, short
    pages whose missing words are the running head, which is left out on purpose; and p. 59 of the varieties exposition, where the
    text layer runs $\mathrm{Cube}_i$ together as "Cubei". The rest are running heads and words the text layer splits differently.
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

## Corrections

- 11 December 2026: in `res-large-characteristic-2026-12-08.tex` (Section 3.8, p. 20 of the PDF) the transcription had `$B_n(r)=2n(2003)^{r}/\kappa_{n-1}$`. The PDF prints the factor `r` on the baseline, not as an exponent: `$B_n(r)=2n(2003)r/\kappa_{n-1}$`. The LaTeX and its PDF are corrected. The run RES_HUMAN_1_C5 (GPT-6 Astra (OpenAI), ChatGPT Pro mode) found it; Claude Opus 5.5 at effort max checked it against the PDF.
- 11 December 2026: a sweep of all fourteen transcriptions for symbols set at the wrong level (comparing glyph sizes with the original PDFs, then checking every flagged spot against the rendered page) found two more. In `res-F-finite.tex` and `res-F-finite-2026-12-07.tex` (Proposition 3.3(e), p. 15 of both PDFs) the transcription had `$\sqrt{\pi R_0}$`; the PDFs print `$\sqrt{\pi_{R_0}}$`. In `res-mixed-characteristic-2026-12-08.tex` (Section 9.2, p. 64 of the PDF) the transcription had `$p - b\prod_i \log(1+tY_i)^{\alpha_i} s(g)$`, a product of logarithms; the PDF prints `log` in the subscript of the product, beside `i` and on the same baseline: `$p - b\prod_{i\;\log}(1+tY_i)^{\alpha_i} s(g)$`. The LaTeX and the PDFs are corrected; in each PDF only the page with the correction changes. Claude Opus 5.5 at effort max ran the sweep and the checks.

## Rights

The expositions were written by an LLM and published anonymously. This transcription was made by AI. Neither has a human author, and
in our understanding neither is protected by copyright. Where any right of ours exists in the transcription, it is dedicated to the
public domain under CC0 1.0 ([`LICENSE`](LICENSE)). If you hold rights in this material and object to its publication here, please
open an issue and we will take it down.
