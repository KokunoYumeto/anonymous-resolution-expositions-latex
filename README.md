# LaTeX of the expositions of the anonymous Lean proof of resolution of singularities

On 6 December 2026 Bhargav Bhatt and János Kollár posted, at https://www.math.ias.edu/~bhatt/resolutions/index.html, an anonymous
Lean proof of resolution of singularities and semistable reduction in positive and mixed characteristic (about 4.5 million lines in
38,409 files). The proof came with five PDF expositions, which an LLM wrote from the Lean code. Bhatt and Kollár make no mathematical
claim of their own and do not vouch for the expositions. Only the PDFs were published.

This repository holds editable LaTeX (and compiled PDFs built from this LaTeX) for the five initial expositions.

| LaTeX | Compiled PDF (from this LaTeX) | Original PDF on Bhatt's page | Pages |
|---|---|---|---:|
| [`tex/overview.tex`](tex/overview.tex) | [`tex/overview.pdf`](tex/overview.pdf) | `overview.pdf` | 105 |
| [`tex/res-local-uniformization.tex`](tex/res-local-uniformization.tex) | [`tex/res-local-uniformization.pdf`](tex/res-local-uniformization.pdf) | `res-local-uniformization.pdf` | 52 |
| [`tex/res-varieties.tex`](tex/res-varieties.tex) | [`tex/res-varieties.pdf`](tex/res-varieties.pdf) | `res-varieties.pdf` | 158 |
| [`tex/res-quasi-excellent.tex`](tex/res-quasi-excellent.tex) | [`tex/res-quasi-excellent.pdf`](tex/res-quasi-excellent.pdf) | `res-quasi-excellent.pdf` | 36 |
| [`tex/res-F-finite.tex`](tex/res-F-finite.tex) | [`tex/res-F-finite.pdf`](tex/res-F-finite.pdf) | `res-F-finite.pdf` | 116 |

## Related work

- **Human-readable proofs of the mechanisms left to the Lean:** see [`resolution-of-singularities-workbench` (WB-0165 v0.2)](https://github.com/KokunoYumeto/resolution-of-singularities-workbench/tree/main/work/WB-0165/v0.2), which holds the 1,496-page working volume, 17 standalone topic/in-progress partial PDFs, 28 component PDFs, and 4 cross-model proof packs.
- **Subsequent expositions posted on Bhatt's page after 6 December 2026** (mixed characteristic over complete local rings, semistable reduction over DVRs/curves, large characteristic, and foliations in characteristic 0) are listed at <https://www.math.ias.edu/~bhatt/resolutions/index.html> and have not yet been converted to LaTeX here.

## How it was made

- **Transcription:** Claude Opus 5.5 (Anthropic) at effort high, over the Message Batches API, on 8 December 2026. Each of the 467
  pages was one request, holding the page as a one-page PDF with the text layers of the neighbouring pages.
- **Joining:** the pages were joined in order. Seven page breaks where two pages disagreed about which environments were open were
  repaired; each repair moves or adds the end of a list, statement, table or proof at the break, and no text was changed.
- **Checks:**
  - Each file compiles with pdfLaTeX without errors.
  - For every page, the words of the PDF's text layer were looked up in the LaTeX of that page ([`notes/WORD_CHECK.tsv`](notes/WORD_CHECK.tsv)).
    On average 97.8% of a page's words are found. The rest are running heads, which are left out on purpose, and words the text
    layer splits differently.
- **Notes:** [`notes/`](notes/) lists, per page, the misprints kept as printed (61), the symbols the page image left in doubt (87),
  and the layout choices.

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
