# WORKLOG — Paris Chic VER.2 rebuild

## 2026-11-28

### Done
- Figma access fixed (`.env` + `.gitignore`), file key `qgDXKs0H0JQ0lMBx0rIs7x`.
- `docs/figma-ver2-spec.md` created from VER.2 (tokens, per-section text/colours/fonts/spacing, node IDs).
- Announcement bar: "Free delivery across the UAE", cream bg, navy text, chevrons.
- Header: navy `#0A1128`, nav `#FAF5F2` 14/500, search field `#DDD8D0` radius 32, EN pill, UAE country, icons.
- Hero: correct image `sp-hero.jpg`, H1 `#06112C` Playfair 48/1.2 (max 483), subtext 14, "Shop Sunglasses" (rouge) + "Discover Optical Frames" (outline), navy exclusive badge with lens image.
- Locale keys `sections.parischic_home.announcement` + `search_placeholder` (EN/AR).

### Incident / fix
- `templates/index.json` was temporarily reduced to hero-only, removing 7 homepage sections. Restored all 8 sections; only the hero block/settings changed.

### Continued — VER.2 homepage sections wired
- `templates/index.json` now runs: hero → eyewear → designers → new arrivals → confidence → why-us → chic club.
- Added all `sections.parischic_home.*` locale keys (EN/AR) for shop_now, chip_all, confidence, chic club.
- Eyewear collections: `optical-frames` / `sunglasses`; New arrivals collection: `new-arrivals`.
- Verified: all 7 section IDs render, 0 Liquid errors.
- Footer rebuilt to VER.2: navy `#0A1128`, brand + WhatsApp + email, Top categories / Customer Care / About Paris Chic columns, social, "We accept" payments, Figma copyright.
- Added `sections.parischic_footer.*` keys (EN/AR) for the new footer columns.
- Verified: footer renders, 0 Liquid errors / missing translations.
- Eyewear fixes: intro card now 282px (was collapsing → vertical text), header arrows replaced with "View all", turquoise vendor badge restyled to plain uppercase label.
- Confirmed hero copy renders at 1440 and 2048 (if missing in browser, hard refresh).

### Open
- Header menu labels (Eyewear / Designers / New arrivals / Our Story) must be set in Shopify Admin → Navigation → `main-menu`; not editable from theme files.
- `shopify theme check` timed out locally; run in a normal terminal.
- Body font conflict: Figma uses Montserrat; `agent.md` said Poppins. Using Montserrat.

### Continued — Product page (Figma `#645:1371`)
- New `sections/parischic-product.liquid`: breadcrumb, thumb column (78px) + main image (588×734) + arrows, brand pill, title, type/meta, tag material line, price (sale strike), promo line, colour line + 72px swatches, size line + Size guide link, add-to-cart form + wishlist, trust box (`#F8F5F2`), WhatsApp help line.
- Tabs section: Product details / Size guide / Shipping & returns / Reviews, 2px navy active underline, content 64/120, left copy 792 + right image 384.
- Size-guide diagrams downloaded from Figma to `assets/sp-size-diagram-1.png` / `-2.png`.
- `templates/product.json` rewired to `parischic-product` + related-products + disclosures.
- Locale keys `sections.parischic_product.*` added EN/AR.
- Fixed: `form` tag filter arg (`id` precomputed), nil `image_url` on swatches, "1 colors: Default Title" hidden, material tags exclude product type.
- Dev server was stale and did not index the new section file (site 500). Pushed section + template to development theme `194271117611` and restarted `shopify theme dev` on port 9292.
- VERIFIED: product page 200 EN + AR, 0 Liquid errors, tabs/brand/title/price/trust render.

### Open (product)
- Sample products are sold out, so ATC shows "Sold out" until stock is set in admin.
- Variant swatch click updates price/image/hidden id but not availability label or URL.
- Reviews tab is a placeholder (no reviews app).

### Continued — Product details tab (Figma specs)
- Added the specifications grid to the Product details tab: two 384px columns, 16px row padding, `#DDD8D0` dividers, 160px 14/600 `#43485C` labels, bulleted 14px values.
- Rows: Brand, Model, Color code, EAN (left) / Shape, Frame material, Lens color, Measurements (right).
- Data: Brand = vendor; Color code = selected colour or first non-type tag; Model = SKU; EAN = barcode; others from `product.metafields.specs.*` (falls back to `custom.*`, `details.*`, `my_fields.*`).
- Removed the standalone `disclosures` section from `templates/product.json` — its warranty block duplicated the Shipping & returns tab and left a large empty band.
- Added `sections.parischic_product.spec_*` labels EN/AR.
- VERIFIED: product 200 EN + AR, 0 Liquid errors, specs grid renders, no duplicate warranty block.
- BG fix: Figma has only the tab strip white (`#FFFFFF`); the panel content sits on `#F8F5F2`. Moved white/bottom border to a `.sp-pdp__tabstrip` wrapper and set `.sp-pdp__tabs` + panels to cream.
- Detail-tab image now reuses the main gallery image (`first_image`) instead of `product.images[1]`.
- Added `sections/parischic-related.liquid` ("You may also like"): H3 28/1.4, 4-col grid gap 24, Figma product card (282px beige media, wishlist heart, "Try it now" pill, quick-add "+", brand/name/price/colour dots). Uses a collection (default `all`), excludes the current product, limit 4. Wired into `templates/product.json` replacing the Sense `related-products`.
- Card polish: `mix-blend-mode:multiply` on the product image so white-background shots blend into `#EFEAE4`; larger image padding; pill/quick-add moved inside the media wrapper so absolute positioning is correct.
- Locale keys `related_title`, `try_it_now` EN/AR.

### Continued — Mobile product page (Figma #596:2882)
- Gallery: thumbs/arrows/"See it on me" hidden under 749px; full-width 390px image; 3-dot slider below (12px 0 padding), dots clickable and synced with the gallery JS.
- Info: padding 8px 0 24px inside the 16px page gutter, title 26/1.3.
- Tabs replaced by accordions under 749px: tab strip hidden, each panel gets a mobile-only header (16/600 `#0A1128`, 16px vertical padding, bottom 1px `#DDD8D0`, plus icon that becomes minus when open). Product details open by default; opening one closes the others. Duplicate in-panel H2 hidden on mobile.
- Related "You May Also Like" under 749px: horizontal snap carousel, 62%-wide cards, gap 16, dots below synced to scroll position; section padding 24 0 32.
- VERIFIED: product EN + AR 200, 0 Liquid errors, 4 accordion headers, 6 gallery dots, related dots container + JS present.
- FILES: sections/parischic-product.liquid, sections/parischic-related.liquid, WORKLOG.md, agent.md

### 2026-11-28 — Reviews section (Figma #596:2755)
- DID: Replaced the empty "No reviews yet." reviews panel with the Figma reviews design: summary header ("Client feedback" label, 36px Playfair title "Perfect fitting", 16px navy stars, summary line) + outline "Write a review" button on the right; 3 review cards grid (gap 32×24, beige fill, 24px padding, min-height 194px; card: 12px stars + quote + name/meta). Mobile shows only the summary line + stars inside the closed-by-default accordion (grid/header hidden under 749px; two-col grid 750–989px).
- FILES: sections/parischic-product.liquid, locales/en.default.json, locales/ar.json, WORKLOG.md, agent.md
- VERIFIED: EN + AR 200, 0 Liquid errors; summary and grid render, placeholder "No reviews yet." gone.
- NOTES: Review copy is the Figma sample content — the merchant should replace it with real reviews via theme editor or connect a reviews app; "Write a review" links to /pages/contact.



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

### 2026-12-05 — Audit Item 1 re-verified: stale, already fixed
- DID: Re-checked AUDIT_REPORT Item 1 (mobile mega menu accordion animation). The audit was stale: snippets/header-drawer.liquid already uses a JS-based toggle (`<button aria-expanded aria-controls>` + document-level click handler setting `panel.style.maxHeight`), with working CSS (`max-height: 0` → `scrollHeight` transition, 0.35s cubic-bezier). No dead `details[open] > .menu-drawer__submenu-accordion` rule remains. Updated AUDIT_REPORT.md: Item 1 heading/body marked RESOLVED (audit stale), summary table row 1 set to RESOLVED/No, closing line rewritten — no real issues remain across the 7 audit items.
- FILES: AUDIT_REPORT.md (heading/body, summary table row 1, closing line), WORKLOG.md
- NOTES: Minor non-blocking quirks noted but out of scope — accordion maxHeight not reset on window resize; panels stay open when the drawer is closed. Outer drawer container still uses native `<details>` (Dawn shell, unrelated to Item 1). Not committed (commit only on explicit request).

### 2026-12-13 — Reserve Fitting removed (dropped feature)
- DID: Removed the dropped Reserve Fitting feature after GitHub issue #1 was closed as not_planned. Deleted sections/parischic-reserve-fitting.liquid, snippets/reserve-fitting-modal.liquid and templates/page.reserve-fitting.json. Removed the global modal render from layout/theme.liquid, the reserve_fitting block and its schema from sections/main-product.liquid, the Reserve Fitting button and its schema setting from sections/parischic-visit-us.liquid, and all related EN/AR locale keys (sections.reserve_fitting, product_page.reserve_fitting_btn, product_page.or_call, visit_us.button_2_text). agent.md now records not to reintroduce it.
- FILES: layout/theme.liquid, sections/main-product.liquid, sections/parischic-visit-us.liquid, locales/en.default.json, locales/ar.json, agent.md, WORKLOG.md
- VERIFIED: Repo-wide grep for reserve-fitting / openReserveFitting / button_2_text / or_call returns only the agent.md note; both locale JSON files parse; deleted files remain recoverable from git history.
- NOTES: Live /pages/reserve-fitting already returned 404 before this change. Local source only — no push or publish. Not committed (commit only on explicit request).

### 2026-12-13 — Hero split layout for RTL
- DID: Rebuilt the desktop hero as a true split: image occupies the inline-end half, content sits on an opaque cream panel on the inline-start half. Removed the gradient overlay on desktop so headline/subtext are never over the photo; badge stays on the image side. Scoped to `min-width: 750px` so mobile keeps its stacked layout.
- FILES: sections/parischic-hero-slideshow.liquid, WORKLOG.md
- VERIFIED: Local preview `/ar-ae` at 1440px — image x=0..720, content x=720..1440, overlay `display:none`, no overlap; screenshot `preview_ar_split2.png`. EN is intentionally unchanged — the rule is scoped to `[dir="rtl"]`.
- NOTES: No push or publish. Not committed (commit only on explicit request).

### 2026-12-13 — AR copy wired through locale keys
- DID: Replaced English section-setting defaults with locale keys on AR paths (`request.path contains '/ar'`) across hero, eyewear tabs/chips/intro, designers, new arrivals, why-us and chic club. Added EN + AR keys under `sections.hero`, `sections.parischic_home`, `sections.why_us.point_*` and `sections.chic_club.body`. Hero AR copy changed to the Try-at-Home wording: headline, subtext and buttons now come from `sections.hero.try_*`.
- FILES: sections/parischic-hero-slideshow.liquid, sections/parischic-eyewear.liquid, sections/parischic-designers.liquid, sections/parischic-new-arrivals.liquid, sections/parischic-why-us.liquid, sections/parischic-chic-club.liquid, locales/en.default.json, locales/ar.json, WORKLOG.md
- VERIFIED: Local preview `/ar-ae` — headline "جرّبها في بيتك. وادفع فقط مقابل ما تحتفظ به.", buttons ["تسوق نظارات الشمسية", "كيف تعمل"]; both locale files parse after edits. EN paths still use their original section settings.
- NOTES: Product/vendor names intentionally stay in English. No push or publish. Not committed (commit only on explicit request).

### 2026-12-13 — Hero split reverted to Figma layout
- DID: Removed the RTL-only split-hero rules. Figma VER.2 (Delivery, node `552:3450`) defines a full-width 1440x445 hero with overlay copy, so the section is back to full-bleed image + gradient. Arabic Try-at-Home copy and the other AR locale overrides stay.
- FILES: sections/parischic-hero-slideshow.liquid, WORKLOG.md
- VERIFIED: Local preview `/ar-ae` at 1440px — image 0..1440 full width, RTL gradient overlay present, headline "جرّبها في بيتك. وادفع فقط مقابل ما تحتفظ به.".
- NOTES: No push or publish. Not committed (commit only on explicit request).

### 2026-12-13 — RTL hero image mirrored
- DID: Added `[dir="rtl"] .sp-media { transform: scaleX(-1); }` so the hero subject sits on the left in Arabic, matching the KSA Home Desktop RTL Figma frame. EN untouched.
- FILES: sections/parischic-hero-slideshow.liquid, WORKLOG.md
- VERIFIED: Local preview `/ar-ae` at 1440px — computed transform `matrix(-1,0,0,1,0,0)`, subject on left, Arabic copy unchanged.
- NOTES: No push or publish. Not committed (commit only on explicit request).

### 2026-12-13 — Why-us "Stories Behind the Designs" image position fixed
- DID: The lpl portrait's special `center 20%` crop was computed into `panel_pos` but never written to the DOM — the inline style still used `block.settings.image_position | default: 'center'`, so the tall portrait rendered with a plain center crop and the glasses/face were cut off. Wired the inline `--panel-pos` custom property to the computed `panel_pos` value so the intended crop applies.
- FILES: sections/parischic-why-us.liquid, WORKLOG.md
- VERIFIED: Static diff — only the inline style line changed; `panel_pos` is assigned on every branch (default `center`, overridden to `center 20%` when `image_asset` contains `lpl`), and `.sp-why__panel.is-open` consumes `var(--panel-pos, center)`. No live render check yet (dev server blocked on Shopify device auth).
- NOTES: If the panel is still blank (not just mis-cropped) on `/ar-ae`, check the Network tab — Translate & Adapt may have translated the `image_asset` setting string for panel 3; only panel 1 is currently pinned to the canonical filename on AR paths. Not pushed, published or committed.

- DID: In AR, Translate & Adapt had translated the first panel's `image_asset` string into Arabic characters, producing a 404 asset URL and a blank panel. Pinned that panel to the canonical `why-us-panel-4e2fa7.png` on AR paths; EN and other panels unchanged.
- FILES: sections/parischic-why-us.liquid, WORKLOG.md
- VERIFIED: Local preview `/ar-ae` — open panel background URL is `.../assets/why-us-panel-4e2fa7.png` with HEAD 200.
- NOTES: Live store still has the broken translated setting until this is pushed. No push or publish. Not committed (commit only on explicit request).

### 2026-12-13 — Hero copy = direct translation of EN
- DID: Reverted the Try-at-Home campaign wording. AR hero now uses direct translations of the English settings: `sections.hero.heading`, `.subtitle`, `.shop_sunglasses`, `.optical_frames`. Mirrored image and the other AR section overrides stay.
- FILES: sections/parischic-hero-slideshow.liquid, WORKLOG.md
- VERIFIED: Local preview `/ar-ae` — headline "وُلدت في باريس. مستوحاة من العالم.", buttons ["تسوق النظارات الشمسية", "اكتشف إطارات النظارات"].
- NOTES: No push or publish. Not committed (commit only on explicit request).

### 2026-12-15 — Cart returns copy: draft markers removed
- DID: Removed the `(TBC)` draft marker from the cart's `sections.pc_cart.trust_returns` in EN (`"14-day returns (TBC)"` → `"14-day returns"`) and the equivalent Arabic marker `(قيد التأكيد)` in AR (`"إرجاع خلال 14 يوماً (قيد التأكيد)"` → `"إرجاع خلال 14 يوماً"`). Both now match the already-clean `sections.parischic_product.trust_returns` values. No other trust strings touched.
- FILES: locales/en.default.json, locales/ar.json, WORKLOG.md
- VERIFIED: Both locale JSON files parse; `grep -rn -E 'TBC|قيد التأكيد' locales sections` returns 0 results; scoped diff shows exactly two changed lines (the `sections.pc_cart.trust_returns` values), all other trust strings unchanged. No local dev server was listening on 929x, so a live cart render was not re-checked — this is a string-value-only change and cannot introduce Liquid errors.
- NOTES: No push or publish. Committed as 23186ed and merged into main; live theme publish still pending.

### 2026-12-15 — AR hardcoded strings localized (issue #5)
- DID: Replaced the remaining hardcoded English user-facing strings on AR paths with locale keys: card-product "Try it now" → `sections.parischic_product.try_it_now` (existing key), "Add to Wishlist" title → `general.add_to_wishlist` (new), footer "Social media" heading → `sections.parischic_footer.social_media` (new), and the four "Wishlist" aria-labels (header, PDP, related, card) → `general.wishlist` (new). New keys added to EN + AR together; EN values match the original English text so EN paths are unchanged.
- FILES: snippets/card-product.liquid, sections/parischic-footer.liquid, sections/header.liquid, sections/parischic-product.liquid, sections/parischic-related.liquid, locales/en.default.json, locales/ar.json, WORKLOG.md
- VERIFIED: grep for Try it now / Social media / Wishlist / Add to Wishlist in the five listed Liquid files returns 0 matches; both locale JSON files parse with all four keys present in EN + AR. No local dev server available, so no live render check — these are key substitutions only.
- NOTES: No push or publish. Not committed (commit only on explicit request).
### 2026-12-15 — Favicon 404 fix (issue #3)
- DID: Added bundled `assets/favicon.svg` (navy rounded square, cream Eiffel-tower mark using the store palette `#0A1128` / `#F8F5F2`). `layout/theme.liquid` now always emits a `<link rel="icon">`: it uses `settings.favicon` when configured and falls back to the bundled asset otherwise, so the browser no longer requests `/favicon.ico`.
- FILES: assets/favicon.svg, layout/theme.liquid, WORKLOG.md
- VERIFIED: Static diff — only the head icon block changed; SVG parses as XML; no other theme files touched. Network/render verification still needs a local preview (dev server is blocked on Shopify CLI device auth, issue #7).
- NOTES: Merchant can still set a custom brand favicon in Theme settings without a code change. No push or publish. Not committed (commit only on explicit request).

### 2026-12-30 03:37 — Return & Exchange Form
- DID: Added a bilingual Return & Exchange request form directly under the policy content on /pages/refund-return-policy (and /ar-ae equivalent), plus a footer Customer Care link anchored to #return-exchange. Confirmed issue #2 (TBC) was already fixed in commit 23186ed; no changes made for it.
- FILES: sections/parischic-return-exchange-form.liquid (new), templates/page.policy.json, sections/parischic-footer.liquid, locales/en.default.json, locales/ar.json, WORKLOG.md
- VERIFIED: Both locale files parse (Shopify comment header stripped); 27 new EN/AR keys with full parity and all 27 referenced in the section; template and section schema JSON valid; shopify theme check (full theme root) reports 0 offenses in the new section or changed files. No live render check: shopify theme dev did not come up (CLI auth blocked, issue #7), so EN/AR 1440/375 visual verification is still pending.
- NOTES: Native {% form 'contact' %} only — submissions go to the store contact inbox (no RMA number, return label or app). No push, publish or commit.

### 2026-12-30 04:00 — Return & Exchange Form on default page template
- DID: Live /en-ae/pages/refund-return-policy uses the Default page template (main-page), not page.policy.json, so the form did not render despite the GitHub→Shopify sync working (footer link was live in EN + AR). Wired parischic-return-exchange-form into templates/page.json after main with an editable only_handle setting set to refund-return-policy, and guarded the section output on page.handle so it appears only on that page.
- FILES: sections/parischic-return-exchange-form.liquid, templates/page.json, WORKLOG.md
- VERIFIED: Section schema and template JSON parse; balanced Liquid if/endif. Live DOM check pending after sync.
- NOTES: No push to Shopify CLI, no publish; relies on the existing GitHub→Shopify theme sync from main.
