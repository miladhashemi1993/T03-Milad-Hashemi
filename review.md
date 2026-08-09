# T03-Milad-Hashemi — grading

Graded against `../../reference-task/` using `../../grading/CHECKLIST.md`.

- **Commit graded:** `94832be` (as submitted, before the fixes below were applied)
- **Files graded:** `src/index.html`, `src/app.css`, `src/fonts.css`

## Score: raw **45/100** + curve **+20** (raw <50) = **final 65 / 100** · Band: قابل قبول (60+)

Raw breakdown: Design 27/60 · Code 18/40. Curve tiers (per `grading/CHECKLIST.md`):
raw `<50`→+20 · `50–69`→+15 · `70–79`→+10 · `≥80`→+0. Band is based on the **final**,
post-curve score.

> **The single biggest problem is that this submission does not render at all.**
> `index.html:7` links `./styles/app.css`, but there is no `src/styles/` directory — the
> stylesheet sits at `src/app.css`. The page therefore loads as unstyled black-on-white
> HTML, and because `fonts.css` is `@import`ed *from* `app.css`, Vazirmatn never loads
> either. The three product images compound it: they use root-absolute `/assets/Image/…`
> paths, which resolve to the filesystem root rather than the repo, so all three are broken
> regardless. Everything below therefore grades the CSS **as authored**, since the
> stylesheet itself is real work — but none of it reached a browser, and it shows: the file
> contains a syntactically invalid declaration (`margin-bottom:;`), an empty ruleset, a
> variable that is used but never declared, and two dead `.badge--*` rules, all of which a
> single page load would have surfaced. Underneath that, the structural gaps are real:
> no `appearance: none` on the selects, checkboxes where radios belong with nothing
> preselected, every number in Latin digits, zero `min-width: 0`, and no `<main>`/`<aside>`.

## Breakdown

### A. Design fidelity — 27/60
| # | Item | Score | Note |
|---|------|-------|------|
| A1 | RTL correctness | 7/8 | `<html lang="fa" dir="rtl">` (`src/index.html:2`) ✓, and text/inputs inherit right alignment from the RTL root. The desktop column order is correct **as written**: `.container { grid-template-columns: 7fr 3fr }` with `.purchase-part { grid-column: 2 / 3 }` (`src/app.css:390-399`) puts the form in the visual-right column and the summary in the visual-left one, matching ref `style.css:793`. Docked one point because the broken stylesheet link means none of this is what a visitor actually sees. |
| A2 | Persian digits + font features | 1/6 | **Every displayed number is Latin.** `3 محصول` (`:97`), `1 تا 3` / `2 تا 5` (`:103,110`), `45,000` / `80,000` (`:105,112`), `100` ×3, `1,550,000` ×3, `2` ×3, `1,450,000` (`:383`), `0` (`:389`), `8,450,000` (`:396`) — not one Persian numeral in the document, against ref `index.html:195,204,236,248,388`. `font-feature-settings: "ss01"` exists (`src/app.css:24`) but with a single axis and no value, versus the reference's four with `"calt" 0` (`style.css:49`). |
| A3 | Vazirmatn font | 2/4 | The best-prepared font setup in the cohort on paper: **five** Vazirmatn `.woff2` weights (Light→Bold) genuinely present in `assets/Fonts/Vazir/`, with five matching `@font-face` blocks carrying correct `font-weight` descriptors (`src/fonts.css:1-28`) — real work, and unlike several submissions the files actually exist. It scores 2 because it never loads: `fonts.css` is reached only via `@import` from `app.css` (`src/app.css:1`), and `app.css` itself is linked at a path that does not exist. Applied as a bare `font-family: "Vazir"` on `body, button, input, textarea` with no `--font` token and no fallback stack, then re-declared on `.state, .city` (`src/app.css:132`), against ref `style.css:24`. |
| A4 | Design tokens / colors | 2/8 | 6 `:root` entries. The palette naming is **inverted** — `--color-primary` is the light grey `#f7f7f7` while the brand red `#cc312d` is `--color-secondary` (`src/app.css:39,42`), which reads backwards against ref `style.css:5,10`. `--color-badge-sec` is used only inside `.badge--secondary`, a rule **no element in the document carries**; that same dead rule references `var(--color-secondary-800)` **twice, a variable that is never declared anywhere** (`src/app.css:199-200`), so both declarations are invalid. `.badge--primary` is dead too. **No radius scale at all** (ref `style.css:16-20`): `2rem`, `4rem`, `1.6rem`, `1.2rem`, `3.2rem`, `1.1rem`, `12px`, `40px`, `44px` — with px and rem mixed for the same role. Hardcoded past the tokens: `#e6e6e6` ×3 (`213,222,277`), `#ebebeb` (`304`), `#cc312d` (`119`), `#1a1b14` (`55` — and note it is a typo of the design's `#1a1814`), `rgba(235,184,17,.25)` (`345`), plus `#606060` and every other colour carried in inline `style=` attributes in the HTML. |
| A5 | Responsive breakpoints | 6/12 | Mobile single-column base ✓ — `.user-info`, `.delivery-address` and `.delivery-method` are plain blocks until the first query (3/3). But there is **no 560px tier**: the 2-column field split and the shipping options both wait until **768px** (`src/app.css:370-388`), so small tablets stay fully stacked far longer than the reference's `560px` (`style.css:742-757`) (1/3). Two-column page grid at 1024px ✓, inside the pre-check's sanity range, but **`position: sticky` appears zero times in the file** against ref `style.css:805-808` (2/3). **No 1200px tier** — 1024px is the last query, so the sidebar never widens (ref `style.css:816-819`) (0/3). |
| A6 | Restyled native controls | 1/8 | **`appearance` appears zero times in the stylesheet.** The two `<select>`s get a background, radius and padding (`src/app.css:122-133`) but keep their native OS dropdown arrow, on the wrong side for RTL, and there is no custom caret anywhere — against ref `style.css:271-286` (0/4). The shipping controls are **`<input type="checkbox">`, not radios** (`src/index.html:102,109`), so both options can be selected at once; **neither carries `checked`**, so nothing is preselected; and there is no `:checked` rule, no `--selected` modifier and no `:has()` — the two options are visually identical in every state, against ref `index.html:229-233` vs `241-245`. The single point is for `input.check-icon` at least being sized deliberately (1/4). |
| A7 | Component completeness | 7/10 | All six groups are present: name and phone; province and city as real `<select>`s, plaque, postal code, address textarea; two shipping options with correct prices; three product rows with quantity controls; a totals card with subtotal `1,450,000`, shipping `0` and grand total `8,450,000` ✓ (ref `index.html:388`); the Zibal gateway note and the CTA. Deductions: **no shipping option is preselected** (−1, ref `index.html:230`); the three product images use root-absolute `/assets/Image/…` paths (`:127,211,295`) that resolve outside the repo, so **all three are broken** (−1); and every input ships empty — no `value`, no `placeholder` — where the reference carries sample data (`index.html:126,138,195,204`) (−1). |
| A8 | Visual polish | 1/4 | Pill radii are there (`4rem` on inputs/selects/shipping, `44px` on `.btn`) ✓ and the `.delivery-method__text` cart badge matches ref `style.css:325-334` ✓. Everything else on this item fails. **`:focus-visible` appears zero times**, and the reset sets `outline: 0` on `*` (`src/app.css:9`) — so keyboard focus is not merely unstyled, it is actively erased page-wide, against ref `style.css:96-100`. The one hover rule (`src/app.css:70-78`) adds `border: 1px solid` to elements whose base style is `border: none`, so **every hover shifts its own box by 2px and nudges its neighbours** — a layout-jitter bug, not a hover state. And the file carries three defects a single page load would have caught: `.purchase-item-title { margin-bottom:; }` (`:247`) is **not valid CSS**, `.purchase-button {}` (`:356-357`) is empty, and `.standard-delivery` declares `padding` twice (`:180,182`). |

### B. Code structure — 18/40
| # | Item | Score | Note |
|---|------|-------|------|
| B1 | Pure HTML + CSS | 6/6 | Full marks. **Zero** `<script>` tags, no framework, no bundler, no build step, no CDN dependency — matching the reference exactly. |
| B2 | BEM naming | 3/8 | Real BEM exists in patches — `user-info__header`, `delivery-address__title`, `delivery-address__text`, `delivery-method__title`, `tipax-delivery__text`, `purchase__detail`, `purchase__total-price`. But the majority of the file is flat kebab-case with no block/element structure at all: `product-img`, `product-info`, `product-price`, `purchase-item-container`, `purchase-item-title`, `purchase-item-volume`, `increase-quantity-icon`, `decrease-quantity-icon`, `quantity-value`, `total-price-label`, `total-price-amount`, `purchase-gate`, `purchase-gate-icon`, `purchase-gate-text`, `purchase-summary-row`, `shipping-cost-row`. The clearest miss: **`.tipax-delivery` and `.standard-delivery` are two separate blocks for one component in two states** — precisely what a `--modifier` is for — and their rulesets are near-identical copies (`src/app.css:152-190`), against ref `.ship-option` / `.ship-option--selected`. The only `--modifier` classes in the file (`.badge--primary`, `.badge--secondary`) are dead code on no element. `.label` and `.amount` are bare single-word globals. Typos: `.form-sectoin` (`:11`), `.purchase-summery` (`:296`). |
| B3 | CSS custom properties reused | 2/8 | 6 variables, genuinely reused for the greys and the red. Against that: **`--color-secondary-800` is referenced twice and never declared**; `--color-badge-sec` is only used in dead CSS; the naming inverts primary/secondary; and there are no radius, spacing or font tokens whatsoever. Worse for this item, the markup carries **~18 inline `style=` attributes** (`src/index.html:15,85,93,94,120,130,137,145,149-155,221,229,305,313,383,389,397,450`) holding colours (`#606060`), font sizes, weights and entire flex layouts — the exact opposite of a reused token layer, and unreachable by any variable. |
| B4 | Mobile-first responsive | 5/5 | Full marks on direction. Base styles are the mobile layout and **both** media queries are `min-width` (768, 1024 — `src/app.css:370,390`), with not a single `max-width` query in the file, matching the reference's cascade discipline (`style.css:742,791,816`). The tiers being too few and starting too late is graded in A5; the way the cascade is built is right. |
| B5 | Grid/flex overflow guard | 0/4 | **`min-width: 0` appears zero times in the file** — against ref `style.css:122,127-130,229,241,275`, where it is load-bearing. The submission then does the opposite in the one place it hurts most: `.purchase-item-container .product-info { width: 26rem }` (`src/app.css:241`) pins a **fixed width** on a flex child inside the sidebar column, and `.product-img` is a fixed `120px` square, so the product rows cannot shrink below ~38rem no matter how narrow the column gets. Combined with `input { width: 100% }` on unguarded grid children, the layout has no way to compress. |
| B6 | Semantic markup + labels | 2/6 | **No `<main>` and no `<aside>`** — the outermost element is `<div class="container">` (`src/index.html:10`), against ref `index.html:104,257`. Three `<section>`s are present ✓ and the product list correctly uses `<ul>`/`<li>` ✓. Label binding is half-broken: `name`, `number`, `plaqe`, `postalcode` and `address` all resolve ✓, but **`for="state"` and `for="city"` point at nothing** — both `<select>`s carry `class="state"`/`class="city"` and **no `id` at all** (`src/index.html:52-54,65-67`), so two of the seven controls are unlabelled, against ref `index.html:160,178`. Headings are also inconsistent: "اطلاعات خرید" is a `<div>` (`:118`) and "انتخاب نحوه ارسال" a `<span>` (`:93`) where the reference uses `<h2>` (`index.html:110,260`). No `<fieldset>`/`<legend>`, not penalised per the Skip list. |
| B7 | Icon reuse (DRY) | 0/3 | No sprite, no `<use>`, no external icon file. The trash icon (two paths, ~1,100 characters of path data) is **pasted verbatim three times** (`src/index.html:184-201,268-285,352-369`), and the plus icon three more times (`:158-180,242-264,326-348`) — where each plus is itself **two identical `<path>` elements stacked**, the second at `stroke-opacity="0.2"`, so the same geometry appears six times over. On top of that every stroke and fill is a **hardcoded literal** — `#CC312D`, `#1A1814`, `black` — which the quick pre-check specifically asks to be `currentColor` or a class, so the icons cannot inherit colour from CSS at all. |

## Gaps found (fixed in the working tree)

1. `src/index.html:7` — **the stylesheet link pointed at `./styles/app.css`, a directory that does not exist**, so the entire page rendered unstyled and Vazirmatn (reached by `@import` from inside `app.css`) never loaded → corrected to `./app.css`. This is the one-line fix that makes every other style in the repo take effect.
2. `src/index.html:127,211,295` — product images used root-absolute `/assets/Image/…`, which resolve to the filesystem root, not the repo → `../assets/Image/…`, relative to `src/`. All three now resolve against the filesystem.
3. `src/app.css:9` — the `*` reset carried `outline: 0`, **erasing keyboard focus page-wide** → removed, and a global `:focus-visible { outline: 2px solid … }` added (ref `style.css:96-100`), plus a `:has(…:focus-visible)` rule so the shipping card shows focus for its now-hidden radio.
4. `src/app.css:70-78` — the only hover rule added a `1px` border to elements whose base was `border: none`, **shifting layout by 2px on every hover** → all inputs, selects, the textarea and the shipping cards now carry a transparent border in their base state, so hover and focus only change its colour.
5. `src/app.css:247` — `.purchase-item-title { margin-bottom:; }`, **a syntactically invalid declaration**, → removed. `.purchase-button {}` (empty ruleset) and the duplicated `padding` on `.standard-delivery` removed too.
6. `src/app.css:199-200` — `var(--color-secondary-800)` was **used but never declared**, inside `.badge--secondary`, itself dead CSS on no element → both `.badge--*` rules deleted along with the now-orphaned `--color-badge-sec`.
7. `src/index.html:102,109` — shipping used **`<input type="checkbox">` with nothing preselected**, so both could be ticked at once and neither started selected → real `<input type="radio" name="delivery">` with the first `checked`, visually hidden, with the selected state driven by `:has(.delivery-option__check:checked)` and a swapped check icon, matching ref `index.html:229-233`.
8. `src/app.css` — **no `appearance: none`, no custom caret** → added to `.select` along with a data-URI chevron at `background-position: left 1.6rem center`, i.e. the visual left in RTL, matching ref `style.css:279-286`.
9. `src/index.html:54,67` — the two `<select>`s had **no `id`**, so `for="state"` and `for="city"` bound to nothing → `id="state"` / `id="city"` added. All 7 controls now resolve, and the empty first `<option value="">` placeholders were dropped.
10. `src/index.html` — **every number was Latin** → all converted to Persian numerals: prices, totals, volumes, quantities, the cart count, the delivery-day ranges, and the new field values. Zero Latin digits remain in rendered text.
11. `src/app.css:24` — `font-feature-settings: "ss01"` (one axis, no value) → the full `"ss01" 1, "ss02" 1, "ss03" 1, "calt" 0` (ref `style.css:49`), extended to `select` as well.
12. `src/index.html` — the trash and plus icons were **pasted three times each** (and each plus was two stacked copies of itself) with **hardcoded `#CC312D` / `#1A1814` / `black`** strokes → extracted into a `<symbol>` sprite (`#ic-plus`, `#ic-trash`, `#ic-check`, `#ic-check-filled`, `#ic-zibal`) referenced by `<use xlink:href>`, with every stroke and fill switched to `currentColor` so CSS drives the colour (ref `index.html:22-98`). Net −180 lines of markup.
13. `src/index.html` — **~18 inline `style=` attributes** carrying colours, sizes, weights and whole flex layouts → all removed and replaced with real classes (`.product-info__top`, `.quantity-controls`, `.purchase-item-title__fa`, `.amount__unit`, `.product-price__unit`, `.purchase-item-volume__unit`, `.user-info__header-light`, …). The only `style=` left is `position: absolute` on the hidden sprite, exactly as the reference does it.
14. `src/app.css` — **no radius scale, several hardcoded colours** → added `--radius-sm`…`--radius-pill` plus `--color-border-2`, `--color-text`, `--color-text-2`, `--color-text-muted`, `--color-page-bg`, `--color-secondary-dark`, `--color-gateway`, and routed every call site through them. A grep for `#` now returns hits **only inside `:root`** (plus the caret data-URI). Mixed `px`/`rem` for the same role normalised to `rem`.
15. `src/app.css:241` — `.product-info { width: 26rem }`, a **fixed width on a shrinking flex child**, and a fixed `120px` thumbnail → `flex: 1; min-width: 0` and a fluid `clamp(7rem, 22vw, 12rem)` thumbnail, so the sidebar can actually compress.
16. `src/app.css` — **zero `min-width: 0`** → added to `.container`, both columns, `.field`, the user-info and delivery-address grid children, `.purchase-item-container`, `.product-info`, `.product-info__top`, `.product-quantity-container`, `.delivery-option`, `.delivery-option__label`, `.purchase-gate` and `.purchase-gate-text` (ref `style.css:122,127-130,229,241,275`).
17. `src/app.css:370-399` — the breakpoint ladder was 768 + 1024 only → **rebuilt as 560 / 992 / 1200**, matching the reference: field rows and shipping options now split 2-up at **560px** instead of 768; the 992px tier gains the **sticky sidebar** that was missing entirely plus `minmax(0, …)` columns; and a new **1200px** tier widens the sidebar to `44rem` and the thumbnails to `11rem` (ref `style.css:742,791,816`).
18. `src/index.html:10` — no `<main>`, no `<aside>` → `<main class="container">` and `<aside class="purchase-part">`, both with `aria-label`/`aria-labelledby` (ref `index.html:104,257`). The `<div>`/`<span>` section titles became real `<h2>`s, and `<title>Jeawaz</title>` became `اطلاعات کاربری - تسویه حساب`.
19. `src/index.html` — all inputs shipped empty → given the reference's sample values (name, phone, plaque `۱۰`, postal `۳۲۱۲۵۶۳۷۴۹۰`, and the address textarea).
20. BEM cleanup (B2): `.tipax-delivery` + `.standard-delivery` — two near-duplicate blocks for one component — collapsed into a single `.delivery-option` with `__check`/`__icon`/`__label`/`__price` elements and a `:has()`-driven selected state; typos `.form-sectoin` → `.form-section` and `.purchase-summery` → `.purchase-summary` corrected; the bare `<div>` wrappers in the address grid given a `.field` class.
21. `src/app.css` — added the page-level chrome the reference has and this file lacked: `min-height: 100vh`, the `--color-page-bg` body background with a white `.container` surface, `img, svg { display: block; max-width: 100% }`, a `prefers-reduced-motion` guard, and `:hover`/`:active` states on the CTA and the quantity buttons.

**Not fixed / left as recommendations:**
- `.label`, `.amount`, `.purchase-gate-*`, `.total-price-*` and the `increase-`/`decrease-quantity-icon`
  pair keep their flat kebab-case names. Renaming the whole vocabulary to BEM is a rewrite
  rather than a scoped fix; the two duplicated *blocks* were merged because that one was a
  structural duplication, not just a naming preference. Recorded in B2 instead.
- `--color-primary` still names the light grey and `--color-secondary` the brand red. The
  inversion is confusing but it is applied consistently, and renaming both ripples through
  every rule in the file for no functional gain.
- The `<fieldset>`/`<legend>` grouping the reference uses (`index.html:116-117,147-149`) was
  not introduced — it is bonus-only per the Skip list.

## Deviations of note (different but acceptable)
- Product thumbnails are real `<img>` files rather than the reference's CSS-gradient
  placeholders — explicitly fine per the checklist preamble.
- Vazirmatn is **self-hosted** as five local `.woff2` weights rather than pulled from
  Google Fonts as ref `index.html:12` does. This is a legitimate and arguably better
  choice (no third-party request), and the files genuinely exist in the repo — the reason
  A3 still deducts is purely that the chain reaching them was broken.
- `font-size: 62.5%` on `html` with `rem` sizing throughout, versus the reference's 16px +
  `px` — a different but consistently applied scaling strategy.
- The gateway mark is the real multi-stop Zibal gradient SVG rather than the reference's
  stylised placeholder — payment-icon branding is on the Skip list. Its two
  `<linearGradient>` definitions were moved into the sprite `<defs>` so the symbol stays
  self-contained.
- The page grid is `7fr 3fr` rather than the reference's `minmax(0,1fr) 400px`. Kept as-is
  at the 992px tier (with `minmax(0, …)` added so it can shrink); the fixed-width sidebar
  arrives at the new 1200px tier instead.

## Status

All fixes above are applied and committed on branch `review/T03-Milad-Hashemi-fixes`.
The score reflects the **as-submitted** code at commit `94832be`; a re-grade after these
fixes would score substantially higher on essentially every item, since the first fix alone
is what lets the stylesheet reach the browser at all.

**Note:** changes were verified by direct inspection plus tag- and brace-balance checks
(HTML: 60/60 `<div>`, 2/2 `<section>`, 1/1 `<aside>`, 1/1 `<main>`, 3/3 `<li>`, 9/9
`<label>`, 8/8 `<button>`, 11/11 `<svg>`, 5/5 `<symbol>`, 2/2 `<select>`, 0 `<script>`; no
duplicate `id`s and all 7 `for=` attributes resolve; no Latin digits in rendered text; CSS
89/89 braces) and by resolving the stylesheet link, the `@import`, every `@font-face` `url()`
and all three image `src`s against the filesystem — not by opening the page in a browser. A
manual check at ~375/560/992/1200px is still recommended.
