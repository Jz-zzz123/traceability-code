# The Positive-Rate Threshold for Traceability Codes

This repository contains the manuscript and LaTeX source for **The Positive-Rate Threshold for Traceability Codes**.

## Overview

A $q$-ary $k$-traceability ($k$-TA) code of length $\ell$ enables nearest-neighbor identification of at least one member from any colluding coalition of size at most $k$. Let $M_{k,\ell}(q)$ denote the maximum cardinality of a $q$-ary $k$-TA code of length $\ell$, and define its asymptotic rate by

$$R_k(q) \triangleq \limsup_{\ell \to \infty} \frac{\log_q M_{k,\ell}(q)}{\ell}.$$

We completely determine the alphabet threshold for positive asymptotic rate for all $k \ge 3$, resolving the open problem of Barg and Kabatiansky (2004) and Blackburn, Etzion, and Ng (2010), and we also establish exact maximum code sizes at the smallest nontrivial blocklengths $\ell = k+1$ and $\ell = k+2$.

## Main Results

1. **Positive-Rate Threshold (Theorem 1.1).** For all integers $k \ge 3$ and $q \ge 2$,

   $$R_k(q) > 0 \iff q \ge k^2 - \lfloor k/2 \rfloor.$$

   - Confirms the conjectured Plotkin-type barrier unconditionally throughout $q \le k^2 - \lfloor k/2 \rfloor - 1$ (without linearity or minimum-distance assumptions).
   - Shows that the sufficient alphabet size $q \ge k^2 - \lceil k/2 \rceil + 1$ of Blackburn, Etzion, and Ng is exact for odd $k$, and lowers it by one to $q = k^2 - k/2$ for even $k$.
   - Settles the benchmark case $k = 3$: $R_3(8) > 0$ and $R_3(7) = 0$.

2. **Exact Sizes at Short Blocklengths (Theorem 1.2).** For all integers $k \ge 2$ and $q \ge 1$,

   $$M_{k,k+1}(q) = \max\left\lbrace q, \left\lfloor \frac{(k+1)(q-1)}{k} \right\rfloor \right\rbrace,$$

   and for $k \ge 3$, $M_{k,k+2}(q) = M_{k,k+1}(q)$.

## Repository Contents

| File | Description |
| :--- | :--- |
| `The_Positive_Rate_Threshold_for_Traceability_Codes.pdf` | Compiled single-column PDF manuscript |
| `main.tex` | Single-column LaTeX source |
| `biblio.bib` | BibTeX bibliography |

## Building from Source

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Or with `latexmk`:

```bash
latexmk -pdf main.tex
```
