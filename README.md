# Differential Topology and Quantum Field Theory

Detailed notes, 3093 pages, that develop differential topology together with the quantum field theory in which it appears. They follow Charles Nash, *Differential Topology and Quantum Field Theory* (Academic Press, 1991), chapter by chapter, and carry out every step.

**Chandra Prakash**, with Claude (Anthropic), under the author's supervision.

- **PDF:** [`Differential-Topology-and-QFT.pdf`](Differential-Topology-and-QFT.pdf). The latest version is also on [lunar-photon.github.io](https://lunar-photon.github.io).
- **Part I, the Toolkit (T1–T5):**
  - differential forms;
  - integration, Stokes' theorem and curvature;
  - Lie groups and gauge fields;
  - Clifford algebras, spinors and Dirac operators;
  - the renormalisation group.
- **Part II (Chapters 1–13):** Nash's chapters in his numbering, plus Chapter 13 on the mass gap.

## Building

```sh
latexmk -pdf main.tex
```

This needs a full TeX Live installation (2023 or later). Expect three passes and several minutes for about 3000 pages.

## Layout

| Path | Contents |
|---|---|
| `main.tex` | Title page and chapter order |
| `notes.sty` | Page style, colour palette, the box environments and the notation macros |
| `chapters/preface.tex` | Preface |
| `chapters/chT1.tex` – `chT5.tex` | Part I, the Toolkit |
| `chapters/ch01.tex` – `ch13.tex` | Part II, one file per chapter |
