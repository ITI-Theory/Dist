# [T]-Theory — Supplementary Materials

Printable and distributable artefacts. These are not the formal academic
record; formal records and DOI metadata live in `zenodo/`.

---

## Files

### `ttheory-cheatsheet.pdf`

A four-page reference for [T]-Theory: the Gateway booklet, rebuilt from the books at
each release. Its eight panels: the master field equation; the type-theoretic
architecture (HoTT, Lean 4); attractor dynamics; the 11D decomposition (M-theory,
BFSS, Hořava–Witten); the scale map; the key identifications across the domains;
the clinical framework; and the Lean 4 verification status. It carries the author,
the licence and the links it needs, so it stands on its own as a download.

Use it as a compact working map. It is not a proof certificate: Lean checks
named statements under their definitions and axioms, and the current proof
surface still includes axioms and `sorry`s as documented in U.

**Download:** [`ttheory-cheatsheet.pdf`](https://github.com/ITI-Theory/Dist/blob/main/stuff/ttheory-cheatsheet.pdf)

---

### `t-theory-sticker.png`

The [T]-Theory sticker: the symbol, `[T]`, and the QR code to https://www.t-theory.org/. Suitable for printing as a
die-cut sticker (recommended: 90×90 mm on white vinyl, or 50 mm circle for laptop use).

**Download:** [`t-theory-sticker.png`](https://github.com/ITI-Theory/Dist/blob/main/stuff/t-theory-sticker.png)

### The labels (Brother PT-P900Wc, 360 dpi)

- [`t-theory-label-symbol.png`](https://github.com/ITI-Theory/Dist/blob/main/stuff/t-theory-label-symbol.png): the
  symbol and the code, 32 × 55 mm on 36 mm tape.
- [`t-theory-label-wordmark.png`](https://github.com/ITI-Theory/Dist/blob/main/stuff/t-theory-label-wordmark.png): the
  name, `[T]-Theory`, the code and `t-theory.org`, 32 mm wide on 36 mm tape.
- [`t-theory-label-strip.png`](https://github.com/ITI-Theory/Dist/blob/main/stuff/t-theory-label-strip.png): the name
  and the address on one line, no code, 18 mm high on 24 mm tape.

In P-touch Editor: Insert, Image. All are made in U from TTLib.Media, the one place for the marks and the codes, and
every code is checked against it before it comes here.

---

### Lulu cover-wrap source

The shared XeLaTeX full-wrap renderer lives in
[`U/paper/lulu-cover/`](https://github.com/ITI-Theory/U/tree/main/paper/lulu-cover).
It generates one back-cover/spine/front-cover PDF from the exact custom
template Lulu supplies after the matching interior has been uploaded. Its
geometry is never inferred from paper thickness or a generic spine formula.

`lulu-cover-template/cover-omnibus-v2.tex` is retained as an early front-cover
art proof only; it is not an uploadable Lulu cover wrap.

**Browse:** [`lulu-cover-template/`](https://github.com/ITI-Theory/Dist/tree/main/stuff/lulu-cover-template)
Paired with: [`Dist/lulu/01-omnibus-v2.pdf`](https://github.com/ITI-Theory/Dist/blob/main/lulu/01-omnibus-v2.pdf)

---

*The distribution's counts (the papers, the datasets E1/D1/D2, the page counts)
are in `PAPERS.yaml` and the folders' own READMEs (nlm-max, lulu), not copied
here.*
