# Quarto report demo

The website repository root contains `trust-transfer-demo.qmd`, the Quarto source for a **synthetic-data publishing demo**. It does not read or contain files from the Trust Transfer project.

## Render locally

From the website repository root, run:

```powershell
quarto render .\trust-transfer-demo.qmd --to html --output-dir .\projects\trust-transfer-demo --output index.html
```

Quarto executes the Python example and writes a self-contained HTML page to `projects\trust-transfer-demo\index.html`. Jekyll excludes the `.qmd` source and Quarto's intermediate assets; the rendered report remains available as a static page.

## Preview and publish

Open the generated `projects\trust-transfer-demo\index.html` in a browser to preview it locally. The website link is `/projects/trust-transfer-demo/`.

GitHub Pages does not run Quarto for this site, so render the HTML first, then commit both the source and generated HTML and push them to the branch configured for Pages. After the Pages deployment finishes, the report should be available at:

[https://jomidokunmain.github.io/projects/trust-transfer-demo/](https://jomidokunmain.github.io/projects/trust-transfer-demo/)

GitHub Pages is public. Do not publish participant-level data, identifiers, or research findings until they have been reviewed and approved for public release.
