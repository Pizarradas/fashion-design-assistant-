# Estilo de Jose

My personal style guide for autumn and winter 2026, on a single web page. It covers which colours suit me and why, what to wear with what, and where to buy it.

### [Open the guide →](https://pizarradas.github.io/fashion-design-assistant-/)

[![Cover of the guide: navy blazer, cream roll-neck and charcoal trousers](readme/cover.jpg)](https://pizarradas.github.io/fashion-design-assistant-/)

The guide is in Spanish. It is written for one person, so take the advice as an example and not as rules for everyone.

## What's in it

- A palette split into 70% base, 20% support and 10% accent.
- A colour picker: choose a colour and see what goes with it, what works and what to avoid.
- Ten outfit formulas by garment, two base looks and eight illustrated combinations.
- Another 32 combinations with real products, prices and shop links, which you can filter.
- Notes on shoes, glasses, hair and beard, and a shopping list.

![The colour picker, with navy selected](readme/formulas.jpg)

Prices and stock were checked in autumn 2026 and will have changed since. The illustrations are guides to the outfits, not product photos.

## How it's made

It is plain HTML, CSS and JavaScript, with no build step. The components come from [SYX](https://github.com/Pizarradas/syx), my design system. GSAP and Lenis handle the motion, set up with [skill--gsap-and-lenis](https://github.com/Pizarradas/skill--gsap-and-lenis). The layout follows a 12-column grid worked out with [skill--grid-system](https://github.com/Pizarradas/skill--grid-system), and the numbers are in [`GRID-SPEC.md`](GRID-SPEC.md).

## Run it

Download the repository and double-click `index.html`. Everything works offline except the shop links and two typefaces from Google Fonts, which fall back to system fonts.

[`LEEME.md`](LEEME.md) explains each file, in Spanish.

## Rights

© 2026 José Luis Pizarro. All rights reserved: you can look at this project, but there is no licence to copy, modify or reuse it.

SYX is MIT. GSAP, Lenis and the fonts keep their own licences, in `vendor/` and `fonts/`. The brands and products belong to their owners.
