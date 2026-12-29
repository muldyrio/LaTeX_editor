# $\LaTeX$ Manifesto

This document serves to outline my general philosophy when writing $\LaTeX$, as well as to provide a general style guide for $\LaTeX$ documents. This is heavily inspired by (and at times directly quoting) [the excellent style guide by Evan Chen](https://web.evanchen.cc/latex-style-guide.html), and we will, like Evan, make use of the following keywords:

*The keywords “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).*

While the majority of this document concerns itself with the source `.tex` file itself and not the resulting compiled document, some points in the style guide cover my personal stylistic preferences in the compiled output.

## Philosophy

My main philosophy when it comes to writing $\LaTeX$ can very briefly be summarised as: the source code should be *readable* and *shareable*. *Readability* makes editing, navigation and error correction *much* easier. While many common editors support some form of SyncTeX or similar which undoubtedly makes jumping between source code and compiled output easier, these tools should be used as an aide in easing navigation in large documents and not as a crutch to excuse sloppy code. *Shareability* refers to the idea that any author should be able to contribute to any document without having to delve into lengthy arcane preambles (or worse, a document where half the source code is custom commands before the `\begin{document}`). As such, the ideal setup of a single document that is truly *shareable* MUST consist of only a main `.tex` file, and optionally a bibliography `.bib` file, figures contained in a separate folder and a preamble `.sty` file. The contents of the `.tex` file SHOULD only be things that are unique to this particular document and its contents -- that is, it SHOULD have the following general outline:

```latex
\documentclass[*options]{*type}
\usepackage{*preamble.sty}
\bibliography{*bibliography.bib}

% Optional document specific settings such as \author, \date, etc.

\begin{document}
...
\end{document}
```

In particular, any required and common packages SHOULD be included in the preamble with the only exception being document specific packages that would otherwise break other documents using the same preamble.

The preamble should be easily readable to anyone familiar with $\LaTeX$, and any multi-line custom commands MUST be well-documented with accompanying comments to explain the need for and purpose of the command. In general, custom commands MUST be used in very limited scope only, and only for commands that are used frequently and which cannot be properly typeset inline. This means that otherwise common commands such as `\R` as a stand-in for `\mathbb{R}` MUST NOT be used, ever. Instead, use editing software that allows for snippets such that typing "`\R`" automatically expands to `\mathbb{R}` or similar.

The bibliography MUST have entries separated by an empty line, and the contents of each field of each entry MUST be indented using tabs. The reference for each entry MUST be of the format `FirstauthorYear` e.g. `thomsen26`.

## Style guide

The following list consists of specific requirements that one must adhere to, in order to live up to the above philosophy, as well as some personal stylistic preferences. As mentioned above, many of these points are carbon copies of points made by Evan Chen. See the end of this section for select examples for clarification.

1. Source lines MUST break after the end of each sentence.
2. Quotation marks MUST be [inputted correctly in LaTeX](https://tex.stackexchange.com/a/621924/76888). You MUST NOT type a literal quotation mark `"`
3. Operators like `\sin` MUST be typeset correctly, either using builtin commands or using the `\operatorname` command.
4. Words and abbreviations MUST NOT ever be written using the math alphabet, and must instead be written using `\text` or `\mathrm`; for example, writing $\eta\sim Poisson(\lambda)$ (`\eta\sim Poisson(\lambda)`) is unacceptable and MUST be written $\eta\sim\mathrm{Poisson}(\lambda)$ (`\eta\sim\mathrm{Poisson}(\lambda)`).
5. Grammatical commas and grammatical periods MUST NOT appear in inline math.
6. Delimiters of complex expressions SHOULD be balanced to ease readability, especially in display math. That is, delimiters of equal size SHOULD NOT appear next to each other. One MAY use `\left` and `\right`, but it is preferred to use variations of `\big` and/or mixing delimiters, e.g. writing $x(1+f(x))$ (`x(1+f(x))`) as $x\big(1+f(x)\big)$ (`x\big(1+f(x)\big)`) or $x[1+f(x)]$ (`x[1+f(x)]`).
7. Approximations of predefined operators MUST NOT be used. This means `||` MUST NOT be used in place of `\parallel`, or `.` in place of `\cdot`, etc.
8. For single-line display math, double dollar signs MUST NOT ever be used; the use of `\[ ... \]` instead is REQUIRED.
9. Any display math environment MUST be started and ended on their own line.
10. In display math environments, a line break MUST be inserted before every equality and inequality. A line break MAY be inserted before any binary operator such as `+` or `-` for legibility.
11. Any multi-line display math environment (`align*`, `gather*` etc.) MUST have a line break after each line break in the equation, i.e. after every `\\`.
12. With the exception of the `document` environment at the beginning and end of the main content, *all* environments, including those created by `\[ ... \]`, MUST have their contents indented by a single tab.
13. Any mathematical variables MUST be enclosed in dollar signs, e.g. `let n=2022` is not acceptable and MUST be typeset as `let $n=2022$`. This also includes constants like 1 used in a mathematical context, e.g. `add 1 to both sides` is not acceptable and MUST be typeset as `add $1$ to both sides`.
14. Any command where brackets to denote input is optional MUST use brackets. For example, `x^2` and `\frac12` are NOT acceptable and MUST be replaced with `x^{2}` and `\frac{1}{2}`, respectively.
15. Equations which are never referenced SHOULD NOT be numbered; instead, use unnumbered environments like `\[ ... \]`, `equation*`, `align*` etc.
16. Labels MUST follow the general naming scheme of `type:description` where `type` is the general class of the reference, e.g. theorem, lemma, equation etc. and description is a descriptor of the *contents* of the reference, and NOT the placement of the reference. For example, `\label{pythagoras}` and `\label{thm:4.1}` are both unacceptable and MUST be written `\label{thm:pythagoras}`.
17. When referencing a theorem, lemma etc., the first letter MUST be capitalised; for example, `by theorem \ref{...}` is unacceptable and MUST be written `by Theorem \ref{...}`.
18. When referencing a theorem, inequality etc. named after several people, one MUST use two dashes between the names, e.g. `Cauchy--Schwarz`, not `Cauchy-Schwarz`. When it is named after a single person with a dash in their name, one MUST use only one dash, e.g. `Augustin-Louis Cauchy`, not `Augustin--Louis Cauchy`.
19. Placeholder dots (e.g. $f(x, \cdot\,)$) are generally discouraged, but when used, a small space using e.g. `\,` MUST be inserted before or after any delimiter. That is, $f(\cdot, y)$  (`f(\cdot, y)`) and $f(x, \cdot)$ (`f(x, \cdot)`) are both unacceptable and MUST be written as $f(\,\cdot, y)$ `f(\,\cdot, y)` and $f(x, \cdot\,)$ `f(x, \cdot\,)`, respectively.
20. The differential $\mathrm{d}$ MUST be written using a roman font, i.e. using the `\mathrm` command. When appearing in integrals, there MUST be a small spacing (using e.g. `\,`) before either the integrating measure, or the differential $\mathrm{d}$, if the implied measure is the Lebesgue measure. That is, $\frac{d}{dx}f(x)$ (`\frac{d}{dx}f(x)`), $\int f(x)dx$ (`\int f(x)dx`), $\int fd\mu$ (`\int fd\mu`) and $\int f(x)\mu(dx)$ (`\int f(x)\mu(dx)`) are all unacceptable and MUST be written as $\frac{\mathrm{d}}{\mathrm{d}x}f(x)$ (`\frac{\mathrm{d}}{\mathrm{d}x}f(x)`), $\int f(x)\,\mathrm{d}x$ (`\int f(x)\,\mathrm{d}x`), $\int f\,\mathrm{d}\mu$ (`\int f\,\mathrm{d}\mu`) and $\int f(x)\,\mu(\mathrm{d}x)$ (`\int f(x)\,\mu(\mathrm{d}x)`), respectively.
21. The mathematical constants $\mathrm{e}$ and $\mathrm{i}$ MUST be written using a roman font, i.e. using the `\mathrm` command. That is, $e^{i\pi}=-1$ (`e^{i\pi}`) is unacceptable and MUST be written $\mathrm{e}^{\mathrm{i}\pi}=-1$ (`\mathrm{e}^{\mathrm{i}\pi}`).

#### Personal preferences

The following are merely personal stylistic preferences, that are not expected to be followed in general, but which are noted here for the sake of completeness.

22. Random variables denoted by the Latin alphabet MUST use a sans-serif font (i.e. using `\mathsf`) to distinguish from non-random variables, i.e. one must write $\mathsf{X}$ (`\mathsf{X}`) rather than $X$.

23. One SHOULD almost always use $\varepsilon$ (`\varepsilon`) rather than $\epsilon$ (`\epsilon`).

24. The default probability measure SHOULD be denoted as $\mathbb{P}$ (`\mathbb{P}`) and its arguments SHOULD be in parentheses, e.g. $\mathbb{P}(A)$.

25. Expectations MUST be denoted by $\mathbb{E}$ (`\mathbb{E}`) and its arguments MUST be in brackets, e.g. $\mathbb{E}[\mathsf{X}]$.

26. The operator $\vert\cdot\vert$ can, regrettably, mean many different things depending on context, including

    - The Euclidean norm, i.e. $\lvert x\rvert=\sqrt{x^{*}x}$ for $x\in\mathbb{C}^{d}$

    - The $1$-norm, i.e. $\lvert\alpha\rvert=\sum\alpha_{i}$ for index sets $\alpha\in\mathbb{N}_{0}^{d}$

    - The Lebesgue measure $\lvert S\rvert$ of a set $S\subseteq\mathbb{R}^{d}$

    - The cardinality of countable sets, $\lvert X\rvert=\#X$

    One MUST declare which meaning(s) are used in every document, and one MUST take care to avoid ambiguity when several forms are in use in the same document.



