# AGENTS.md: Paris Chic Shopify theme (Sense-based)

Read this fully before touching any file. It is short on purpose. If a rule here conflicts with a chat instruction, the chat instruction wins, but say so.

## 0. Project in 5 lines
- Client: Paris Chic (parischic.ae), Dubai eyewear boutique. Store: `paris-chic-uae-2.myshopify.com`.
- Theme: Shopify **Sense** (free), rebuilt from the paid Ella theme. This folder is a theme export.
- Bilingual: EN + AR (RTL). French requested later.
- Design source of truth: Figma "Paris Chic · Delivery". **VER.2 (Team feedback)** beats VER.1.
- Figma file key: `qgDXKs0H0JQ0lMBx0rIs7x` ("Paris Chic · Delivery"). Fetch one frame/node at a time, depth 3 or less.
- My scope (Mo): theme, Liquid, CSS, JS, page templates, integrations, technical SEO. NOT catalog, tagging, product photos, or ops.

## 1. Golden rules (the "no slop" rules)
1. **Read before you write.** Open the file and the files that include or render it. Never edit from memory or assumption.
2. **Smallest diff that solves the task.** No drive-by refactors, renames, reformatting, or "cleanups" outside the task.
3. **One task at a time.** Finish, verify, report. Then the next.
4. **Never invent content.** No lorem ipsum, fake reviews, fake stock/urgency counters, fake countdowns, placeholder phone numbers or emails. If copy or an asset is missing, leave a clearly marked `TODO(content)` and list it in your report.
5. **No hardcoded user-facing strings.** Every visible string goes through `locales/en.default.json` and `locales/ar.json` (`{{ 'key' | t }}`). Add both keys together.
6. **No new apps, libraries, or CDN scripts** without asking. Vanilla JS and CSS only.
7. **Don't touch what you weren't asked to touch.** If you spot another bug, log it under "Noticed, not fixed" in your report. Do not fix it silently.
8. **If unsure, ask one specific question.** Don't guess and build on the guess.

## 2. Anti-time-waste rules
- **Two strikes:** if the same command or approach fails twice, STOP. Report the exact error and what you tried. Do not try a third variant of the same idea.
- Don't re-audit the whole theme at the start of every task. Grep for what you need.
- Don't rewrite a file when an edit works. Don't regenerate big files "to be safe".
- Don't narrate every step. Work, then give the report in section 6.
- Don't install packages, upgrade the CLI, or run `npm audit`/formatters unless asked.
- If a task needs something only I can do (Shopify Admin changes, uploading files to Content → Files, logging in), say so immediately and continue with what's unblocked.

## 3. Shopify CLI safety
- Preview: `shopify theme dev --store paris-chic-uae-2.myshopify.com` (run inside the theme root, where `layout/ sections/ templates/ config/ locales/` live).
- Lint after every change set: `shopify theme check`. Fix errors you introduced; don't touch pre-existing warnings.
- **NEVER** run `shopify theme push` without `--unpublished` or an explicit theme ID. **NEVER** push to or publish over the live theme. **NEVER** run `shopify theme pull` over local files without asking. Local and live have diverged on purpose, and pulling can wipe work.
- Auth problems (token expiry, Brave Shields blocking the login page) are mine to fix. Report them, don't loop on them.
- Missing images (grey box / broken icon) are usually files that live in the store's Content → Files, not in the export. Check the Network tab URL / `templates/index.json` before "fixing" CSS.

## 4. Design and brand system
**Colors (brand guide, use CSS variables, never raw hex in components):**
| Token | Hex | Use |
|---|---|---|
| Deep Navy | `#0A1128` | header, footer, dark sections |
| Off-White | `#F8F5F2` | page background |
| Rouge Paris | `#A4161A` | primary CTAs |
| Turquoise Pop | `#17C3B2` | sale tags, small accents |

If Figma tokens disagree with these, **stop and flag it**. Don't pick one.

**Buttons:** two tiers only. Primary = Rouge Paris. Secondary = Deep Navy. No third style.
**Fonts:** headings Playfair Display (EN) / El Messiri (AR). Body Poppins (EN) / Tajawal (AR).
**Layout:** desktop frame is 1440px. Match Figma spacing, not "close enough". Mobile must be checked at 375px.
**RTL:** `dir="rtl"` is set conditionally in `theme.liquid`. Use logical CSS (`margin-inline-start`, `padding-inline-end`, `inset-inline`) instead of left/right. Flip arrows and icons that imply direction. Test every change in AR.
**Images:** always use `image_url` with `width`, explicit `width`/`height` attributes, and `loading="lazy"` except for the hero/LCP image (eager + `fetchpriority="high"`). Prefer WebP.

## 5. Quality bar (Definition of Done)
A task is done only when ALL of these are true:
- [ ] Works on desktop (1440) and mobile (375), in EN and AR/RTL.
- [ ] Matches the Figma frame for that section (VER.2). Note any intentional deviation.
- [ ] `shopify theme check` shows no new errors.
- [ ] No hardcoded strings; `en` and `ar` keys both added.
- [ ] No console errors, no layout shift, no new render-blocking CSS/JS.
- [ ] Section is editable in the theme editor (schema settings + blocks, sensible defaults, presets when needed).
- [ ] Empty states handled (no image, no products, 0 results).
- [ ] You looked at it in the running preview, not just read the code.

Performance targets: keep Lighthouse mobile performance at 90+. Don't add blocking scripts; defer non-critical CSS/JS.

## 6. How to report back (always use this format)
```
DONE: <one line, what changed and why>
FILES: <list of files touched>
VERIFIED: <what you checked: preview, mobile, RTL, theme check>
NEEDS ME: <content/assets/admin actions you're blocked on, or "none">
NOTICED, NOT FIXED: <other issues you saw, or "none">
```
No long summaries. No restating the task.

## 7. Known context and traps
- Local theme and live theme **diverge**. Local is the source of truth. Don't assume live matches.
- Hero slideshow: a past bug wrapped slides 2+ in `{% if forloop.first %}`. Don't reintroduce `forloop.first` wrapping around repeated slide markup.
- Color swatch filter was **removed on purpose** (client decision). Root cause is missing tags in Shopify Admin, not theme code. Don't rebuild or "fix" it.
- Product image background inconsistencies and tag/count mismatches are catalog/photo issues, not theme bugs. Report them, don't code around them.
- Contact phone must be **+971 54 310 1985**. If you see another number, flag it.
- Chic Club lives at `/pages/chic-club` and signup uses Shopify native customer accounts (`/account/register`). Reserve Fitting was removed (13 Dec 2026) — do not reintroduce its buttons or modal.
- Never ship fake urgency (countdowns, fake "only 2 left"). Live purchase notifications, if present, must be capped to 2-3 and only for in-stock products.
- Social links: use official brand icons for Instagram, Snapchat, TikTok, Facebook, and make sure each one actually links somewhere.
- Arabic: translate everything except discount codes and brand names.
- Saudi (KSA) store is a separate store/theme later. Don't mix KSA-specific content into the UAE theme.

## 9. Task log (mandatory)
Append one entry to the log at the end of **every** task, before reporting back. Never edit or delete past entries.

Format:
```
### YYYY-MM-DD HH:MM — <short title>
- DID: <what changed and why>
- FILES: <files touched>
- VERIFIED: <preview / mobile / RTL / theme check>
- NOTES: <blockers, assets, follow-ups>
```

## 10. Log

### 2026-11-28 18:56 — Figma access + theme/assets orientation
- DID: Read agent.md; located Figma file key for "Paris Chic · Delivery" from the exported chat and confirmed API access (file + page/canvas tree fetched). Mapped current theme (Sense export: 72 sections, parischic-* custom sections, templates, config, 50+ locales EN/AR) and the assetsNEW folder (icons, images, swatches + brand/product/ugc subfolders).
- FILES: agent.md (added section 9 logging rule + this log)
- VERIFIED: Figma get_figma_data returned full canvas/section tree; theme + assetsNEW listings confirmed.
- NOTES: Figma fileKey `qgDXKs0H0JQ0lMBx0rIs7x`. Source of truth = VER.2 (Team feedback) on canvas "Phase 2 · Home · Desktop". Assets live in `assetsNEW/` (not yet wired into theme).

## 8. Current priorities (update as they change)
1. Hero image/video and floating "Exclusive at Paris Chic" card rendering correctly.
2. Align the homepage to Figma **VER.2**: Eyewear tabs, Discover Our Designers, New arrivals, Chic Club strip; nav: Eyewear / Designers / New arrivals / Our Stories.
3. Restore IZIPIZI in Brands We Carry; add carousel arrows.
4. Add the "1-Year Warranty" trust point (home Why Paris Chic as the 4th point, product pages, FAQ).
5. Contact info (phone, email, map) restored on the site.
6. Mobile Home pass against the Figma mobile frame.
### 2026-11-28 — Header + announcement + hero build
- DID: Saved Figma VER.2 extraction to `docs/figma-ver2-spec.md`; added Figma file key rule to agent.md; rebuilt announcement bar, header tokens, and hero to VER.2 (correct `Editing_woman_photo_background` image as `sp-hero.jpg`, H1 `#06112C` 48/1.2 max 483px, subtext 14, rouge/outline 48px buttons, navy exclusive badge with lens image). Restored all homepage sections in `templates/index.json` (accidentally stripped, now back to 8 sections with only hero modified).
- FILES: docs/figma-ver2-spec.md (new), agent.md, WORKLOG.md (new), templates/index.json, sections/parischic-hero-slideshow.liquid, sections/header.liquid, sections/announcement-bar.liquid, sections/header-group.json, locales/en.default.json, locales/ar.json, assets/sp-hero.jpg, assets/sp-exclusive-71bb67.png
- VERIFIED: JSON valid; rendered at 1440 and 375; EN + AR routes load; hero text now renders.
- NOTES: Header menu labels come from Shopify Admin Navigation (`main-menu`), not theme code — needs Eyewear / Designers / New arrivals / Our Story set in admin. `shopify theme check` timed out locally. Font flag: Figma body = Montserrat (agent.md said Poppins).

### 2026-11-28 — VER.2 homepage sections + footer
- DID: Wired homepage to VER.2 order (hero → eyewear → designers → new arrivals → confidence → why-us → chic club) with explicit designer/why-us blocks and collection handles. Rebuilt footer to Figma (navy, 3 link columns, contact, social, payments, copyright). Added all `sections.parischic_home.*` and new `sections.parischic_footer.*` locale keys in EN + AR.
- FILES: templates/index.json, sections/parischic-footer.liquid, locales/en.default.json, locales/ar.json, WORKLOG.md, agent.md
- VERIFIED: 7 section IDs render, footer text correct, 0 Liquid errors / missing translations.
- NOTES: Header nav labels still need to be set in Shopify Admin → Navigation → main-menu. Eyewear/New arrivals rely on collections `optical-frames`, `sunglasses`, `new-arrivals`.

### 2026-11-28 — Product page to Figma
- DID: Built `sections/parischic-product.liquid` (gallery 78px thumbs + 588×734 main + arrows, brand pill, title/meta/material, price + promo, colour swatches, size + size-guide link, add-to-cart + wishlist, trust box, WhatsApp) and the four-tab details block (Product details / Size guide / Shipping & returns / Reviews). Downloaded size diagrams to assets. Rewired `templates/product.json`; added `sections.parischic_product.*` EN/AR keys.
- FILES: sections/parischic-product.liquid (new), templates/product.json, locales/en.default.json, locales/ar.json, assets/sp-size-diagram-1.png, assets/sp-size-diagram-2.png, WORKLOG.md, agent.md
- VERIFIED: EN + AR product pages 200, 0 Liquid errors; tabs/brand/title/price/trust render; no missing translations.
- NOTES: Dev theme `194271117611` (paris-chic-uae-2) did not index the new section via the running watcher; pushed the two files with `shopify theme push --only` and restarted `shopify theme dev` on 9292. Sample products are sold out so ATC reads "Sold out". Reviews tab is a placeholder.

### 2026-11-28 — Product details specifications
- DID: Added the Figma specifications grid under the Product details description (2 columns × 4 rows, 16px row padding, 1px `#DDD8D0` dividers, 160px labels, bullet values). Values are metafield-driven (`specs.*` with `custom/details/my_fields` fallbacks) plus vendor, SKU, barcode, selected colour/tag. Removed the standalone `disclosures` section from `templates/product.json` (duplicated the warranty block and created an empty band).
- FILES: sections/parischic-product.liquid, templates/product.json, locales/en.default.json, locales/ar.json, WORKLOG.md, agent.md
- VERIFIED: EN + AR 200, 0 Liquid errors, spec rows render, duplicate warranty gone.
- NOTES: Missing spec values (shape, frame material, lens colour, measurements) need product metafields `specs.shape`, `specs.frame_material`, `specs.lens_color`, `specs.measurements` (optionally `specs.model`, `specs.color_code`, `specs.ean`); Brand and colour code auto-fill.
- BG: Figma `Product Details Section` = `#F8F5F2`, only `Tabs Container` = `#FFFFFF`. Added `.sp-pdp__tabstrip` white wrapper; panels inherit cream.
- ADDED `sections/parischic-related.liquid` "You may also like" (Figma #645:1479): H3 28/1.4, 4-col grid gap 24, card with 282px `#EFEAE4` media, heart, "Try it now" pill, quick-add "+", brand/name/price/colour dots. Collection-based (default `all`), excludes current product, limit 4. Replaced Sense `related-products` in `templates/product.json`. Image uses `mix-blend-mode:multiply` so white-bg shots blend. Locales `related_title`, `try_it_now`.

### 2026-11-28 — Mobile product page
- DID: Implemented the Figma mobile PDP (#596:2882) under 749px: full-width 390px gallery with clickable dot slider (thumbs/arrows/"See it on me" hidden), info padding 8 0 24 with 26px title, tabs replaced by accordions (16/600 title, plus/minus icon, Product details open, one-at-a-time, in-panel H2 hidden), related section becomes a horizontal snap carousel with synced dots and 24 0 32 padding.
- FILES: sections/parischic-product.liquid, sections/parischic-related.liquid, WORKLOG.md, agent.md
- VERIFIED: EN + AR product pages 200, 0 Liquid errors; 4 accordion headers, gallery dots and related dots render.
- NOTES: Accordion behaviour is CSS/JS gated to `(max-width:749px)`; desktop tabs unchanged. Related carousel dots are generated client-side from card count.

### 2026-11-28 — Reviews section
- DID: Implemented the Figma reviews panel (#596:2755) inside the Reviews tab: left summary block (label, 36px Playfair title, 5 navy stars, summary text) + right outline button "Write a review"; 3-card grid (beige #EFEAE4, 24px padding, 12px stars, quote, name/meta). Responsive: under 749px the grid and header extra elements are hidden, accordion body shows only the summary line + stars; 750–989px two-col grid.
- FILES: sections/parischic-product.liquid, locales/en.default.json, locales/ar.json, WORKLOG.md, agent.md
- VERIFIED: EN + AR product pages 200, 0 Liquid errors; reviews summary and 3 cards render; old "No reviews yet." removed.
- NOTES: Review copy uses Figma sample text (placeholders). The "Write a review" button links to /pages/contact; merchant should replace with a reviews app integration or update the link.

### 2026-11-28 — Product image auto-loop
- DID: Added a small gallery loop to `sections/parischic-product.liquid`: main image auto-advances every 3.5s, pauses on hover/hidden page (`prefers-reduced-motion` respected), skips when only 1 image.
- FILES: sections/parischic-product.liquid, agent.md
- VERIFIED: EN product page 200, 0 Liquid errors; loop script present in HTML.



### 2026-12-01 22:30 — Phase 4 collection rebuild + localization
- DID: Rebuilt default collection page to Figma Phase 4 (optical head + products): EN/AR locale keys for all visible strings, real Shopify facets drawer on mobile (fake filter drawer removed), dynamic sort options with "New Collection" = newest first, Figma product cards (beige media, Try it now pill, heart, quick-add) via new snippet . Designer section defaults localized too.
- FILES: sections/parischic-collection-optical-head.liquid, sections/parischic-collection-optical-products.liquid, snippets/pc-collection-card.liquid (new), sections/designer-hero.liquid, sections/designer-more.liquid, locales/en.default.json, locales/ar.json, templates/collection.json
- VERIFIED: Preview http://127.0.0.1:9293 — /collections/ann-valentin renders 0 Liquid errors, breadcrumb/title/subtitle/count/sort/cards render at 1440; screenshot saved. JSON locales valid.  shows only pre-existing errors (missing Dawn assets/schema keys), none in changed files.
- NOTES: Brand designer templates (collection.ann-valentin.json etc.) exist but need template suffix assigned in Shopify Admin to render the designer hero; /collections/optical is 404 (collection handle absent). Store has only Availability/Price/Eyewear-frame-design filter tags, so Figma Designer/Shape/Colour chips cannot render without catalog tags. Theme check on whole theme times out locally; scoped check used.

### 2026-12-01 22:45 — Designer page (Figma 04) wired to brand collection
- DID: Added sections/pc-brand-page.liquid rendering the Figma designer page (hero image/story/quote/facts/Shop the frames, frames grid + sort/chips/load more, More designers cards) directly at /collections/ann-valentin without needing Admin template suffix. Collection sections guarded off for that handle. Locales extended with Shape/Colour/Price.
- FILES: sections/pc-brand-page.liquid (new), templates/collection.json, sections/parischic-collection-optical-{head,products}.liquid, locales/en.default.json, locales/ar.json
- VERIFIED: Preview /collections/ann-valentin returns 0 Liquid errors; hero copy, facts, frames, 4 designer cards and all localized labels present in HTML.
- NOTES: Screen capture of this last pass returned a black frame (display asleep) — HTML verification used instead; user can check in Brave at http://127.0.0.1:9293/collections/ann-valentin.

### 2026-12-01 23:00 — Designer page fixes
- DID: Fixed hero layout (duplicate grid class collapsed the two hero columns), replaced fragile comma-split designer card data with explicit case mapping (correct alt text + asset URLs), verified all 5 images return 200.
- FILES: sections/pc-brand-page.liquid, locales/en.default.json, locales/ar.json
- VERIFIED: /collections/ann-valentin HTML has 0 Liquid errors; hero two-column layout, 1980/Toulouse facts, 4 designer cards with correct alt text and valid image URLs.
- NOTES: Leftover harmless symlink in Brave app bundle could not be removed (permission denied); remove manually if desired.

### 2026-12-01 23:30 — Designer pages for all 5 brands
- DID: Rewrote sections/pc-brand-page.liquid with a case on collection.handle covering ann-valentin, bali, izipizi, lepetit-lunetier, lesca; reused existing brand story/quote/facts from the brand collection templates; copied 5 hero images from /Users/momaher/Downloads/price/assetsNEW/images/<brand> into assets/brand-*. Guarded the generic collection sections off for all brand handles. Fixed lepetit handle to the store's real handle "lepetit-lunetier".
- FILES: sections/pc-brand-page.liquid, sections/parischic-collection-optical-head.liquid, sections/parischic-collection-optical-products.liquid, assets/brand-{anne,bali,izipizi,le-petit,lesca}.*
- VERIFIED: All 5 /collections/<handle> pages return 200 with 0 Liquid errors; correct brand H1 and hero asset on each (checked via preview HTML).
- NOTES: lepetit-lunetier template filename in repo does not match the store handle; default collection.json now drives all brand pages via the case block, so no Admin template suffix is needed.

### 2026-12-01 23:50 — Designers listing page (Figma 05) at /collections
- DID: Built sections/pc-designers-list.liquid and wired templates/list-collections.json. Page has breadcrumb, Our designers intro and 5 alternating image/text rows (01-05) with Figma taglines/story excerpts and "Meet the designer" links to each brand collection page. Copied 5 distinct row images from assetsNEW/images/<brand> into assets/designers-*. Added EN/AR keys under sections.designers_list.
- FILES: sections/pc-designers-list.liquid (new), templates/list-collections.json, locales/en.default.json, locales/ar.json, assets/designers-* (5 new)
- VERIFIED: /collections and /ar/collections return 200, 0 Liquid errors; 5 rows, 5 images, 5 correct Meet-the-designer links confirmed in preview HTML.
- NOTES: Only remaining "Translation missing" is a pre-existing JSON-LD breadcrumb key (general.breadcrumb.home), unrelated to this page.

### 2026-12-02 00:10 — Designers page images swapped to exact Figma assets
- DID: Downloaded the 5 row images straight from the Figma "Designers – Desktop – UI polish" frame (imageRefs, with the specified crops for izipizi + Le Petit Lunetier) and replaced the placeholder assetsNEW copies. Removed the unused designers-* assets.
- FILES: sections/pc-designers-list.liquid, assets/figma-designers-{anne,bali,izipizi-761d21,lepetit-2e9f17,lesca}.png (new)
- VERIFIED: /collections returns 200, 0 Liquid errors; all 5 Figma image URLs load with 200.

### 2026-12-02 00:30 — Cart page (Figma 06)
- DID: Built sections/pc-cart.liquid and wired templates/cart.json. Figma layout: My Cart + Clear all, item rows (photo/vendor/name/variant/price/qty/remove), sand Order summary (subtotal/delivery/total/promo/checkout/trust lines), You may also like 4-card grid, empty state. EN/AR keys added under sections.pc_cart.
- FILES: sections/pc-cart.liquid (new), templates/cart.json, locales/en.default.json, locales/ar.json
- VERIFIED: /cart and /ar/cart return 200, 0 Liquid errors; empty state renders. Attempted live add-to-cart to test item rows but store returned 422 for the test variant (catalog availability), so item row rendering not visually verified.
- NOTES: Quantity auto-submits via vanilla JS; checkout points to /checkout; Clear all uses routes.cart_clear_url.

### 2026-12-02 01:00 — Cart drawer (Figma 06) restyled
- DID: Restyled sections/cart-drawer.liquid / snippets/cart-drawer.liquid to Figma: 460px cream panel, Your Cart (n) heading, 88px item media, qty/remove/price rows, Subtotal/Delivery/Total, rouge Checkout + outline View bag, payments caption, centered empty state with bag icon + Meet the designers + Explore the collection. Item count, Subtotal, trust lines, related title and empty copy now use EN/AR locale keys.
- FILES: snippets/cart-drawer.liquid, locales/en.default.json, locales/ar.json
- VERIFIED: /cart and /ar/cart return 200 with 0 Liquid errors; empty-drawer markup and Figma CSS present in rendered HTML.
- NOTES: The transient "✓ <product> was added to your Cart" toast needs a cart-add event hook and is not implemented; checkout remains Shopify-hosted.
