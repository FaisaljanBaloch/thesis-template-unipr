# Thesis Template Unipr

<p align="center">
  <img src="feature-image.png" alt="University of Parma English LaTeX thesis template preview" width="900">
</p>

An English-language LaTeX thesis template for the University of Parma (UniPR), adapted from the [original Overleaf template](https://www.overleaf.com/latex/templates/template-tesi-unipr/crsyjshswbrf).

&rarr; By [**Faisal Jan**](https://www.linkedin.com/in/faisal-jan-baloch/) and GitHub Copilot. Thank them later :)

## Getting started

1. Open `Thesis.tex` in Overleaf or your LaTeX editor.
2. Update the title-page fields in `Thesis.tex`.
3. Replace the example text in the files included from `Chapters/`.
4. Add your own figures to `Images/` and update the paths in your chapters.

The document class is `theme/uniprthesis.cls`. The `Chapters/Chapter01.tex` file reuses the formatting examples in `Chapters/Formatting.tex`; the numbered chapters are optional and are not included by the default `Thesis.tex`.

## Build

The project uses pdfLaTeX, BibTeX, and the packages required by `theme/uniprthesis.cls`.

```text
pdflatex Thesis.tex
bibtex Thesis
pdflatex Thesis.tex
pdflatex Thesis.tex
```

Alternatively, upload the project to Overleaf and set `Thesis.tex` as the main document.

## Attribution and license

Based on **Template Tesi UniPr** by **UniPr**, originally published on [Overleaf](https://www.overleaf.com/latex/templates/template-tesi-unipr/crsyjshswbrf). The original template is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). This repository contains an English adaptation.

See [LICENSE](LICENSE) for the license notice.
