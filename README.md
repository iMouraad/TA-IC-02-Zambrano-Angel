# TA-IC-02: NewSQL frente a NoSQL (CockroachDB y Apache Cassandra)

Investigación individual de Aplicaciones Distribuidas (UTEQ, 7.º nivel, paralelo B).
Autor: Angel Daniel Zambrano Yong.

## Archivos

- `main.tex`: documento en LaTeX.
- `referencias.bib`: referencias en formato IEEE (biblatex).
- `logo-uteq.png`: logo de la universidad.
- `main.pdf`: documento compilado.

## Cómo compilar

Se necesita una distribución de LaTeX (TeX Live o MiKTeX) con `biblatex`, `biblatex-ieee` y `biber`.

```
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

El resultado es `main.pdf`.
