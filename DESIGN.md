# Gémma: Design Specification

Source: one static mockup (1200×2133) showing three desktop screens.

**How to read the values**
- Sizes assume a **1440px desktop canvas** (mockup scaled about 1.62×) and are rounded. Treat them as close estimates.
- Colours are sampled from the JPG, so they may be a few shades off the source file.
- Items marked **(proposed)** are not visible in the mockup.

## 1. Concept

A contemporary jewellery store for sculptural, fluid silver pieces.

- **Theme:** "Sculptural elegance". Molten metal, organic shapes, baroque pearls.
- **Mood:** editorial, quiet, premium, like a fashion magazine.
- **Contrast:** soft off-white surfaces against deep oxblood and near-black photography.
- **Principles:**
  1. Photography leads and the UI stays out of the way.
  2. Generous space, no shadows, very few borders.
  3. Expressive italic serif for names, plain sans-serif for information.
  4. Soft shapes (pills, large oval) echo the jewellery.

## 2. Colour tokens

| Token | Hex | Use |
|---|---|---|
| `--color-canvas` | `#CFC3C3` | Presentation backdrop; optional wide-screen background |
| `--color-surface` | `#F4F0F1` | Page and header background, light button |
| `--color-tile` | `#EDE7E7` | Product image tiles, unselected size chips |
| `--color-ink` | `#090506` | Headings and primary text |
| `--color-action` | `#181212` | "Add to Cart", selected chip |
| `--color-text-secondary` | `#575354` | Descriptions |
| `--color-text-muted` | `#928E8F` | Breadcrumbs |
| `--color-divider` | `#DDD6D7` (estimate) | Specification row lines |
| `--color-wine` | `#4F1D26` | Feature card mid-tone |
| `--color-wine-deep` | `#370003` | Gradient end |
| `--color-hero-dark` | `#100708` | Hero photo background |

**Gradients**
```css
--gradient-feature: linear-gradient(180deg, #997071 0%, #4F1D26 50%, #370003 100%);
--gradient-gallery: linear-gradient(180deg, #CCB8B9 0%, #846867 50%, #370F10 100%);
```
The mockup gradients are partly photographic lighting. Prefer baking them into the images.

## 3. Typography

Fonts are visual matches, not confirmed from a source file.

- **Display:** `Noto Serif Display`, italic, weight 600. Fallback `Georgia, serif`.
- **UI and body:** `Inter`, weights 300, 400, 600. Fallback `system-ui, sans-serif`.

| Style | Font | Size / line height | Weight |
|---|---|---|---|
| Hero title, line 1 | Display italic | 76 / 80 | 600 |
| Hero title, line 2 | Inter | 72 / 80 | 300 |
| Product page title | Display italic | 56 / 60 | 600 |
| Logo "Gémma" | Display italic | 32 / 40 | 600 |
| Card title | Display italic | 30 / 36 | 600 |
| PDP price | Inter | 32 / 40 | 600 |
| Card price | Inter | 18 / 24 | 600 |
| Body, nav | Inter | 16 / 20 | 400 |
| Spec value, button, labels | Inter | 16 / 20 | 600 |
| Breadcrumb | Inter | 14 / 20 | 400 |

## 4. Layout, spacing and shape

- **Container:** 1440px, side padding 40px, content width 1360px.
- **Grid:** 4 columns of 316px with 32px gutters.
- **Spacing scale:** 4, 8, 12, 16, 24, 32, 40, 56.
- **Header height:** about 104px.
- **Radius:** images and tiles `0`; buttons and chips `999px`; screen frames about 40px (presentation styling, **not** needed on the live site).
- **Elevation:** none.

## 5. Components

### Header
- Left: Catalog, Special Offers, Bestsellers, Collections (about 52px apart).
- Centre: "Gémma" logo, centred on the page.
- Right: Stores, Delivery, Contacts, account icon, bag icon.
- Background `surface`, no bottom border.
- Icons: thin outline, about 20px (Lucide `user`, `shopping-bag`).

### Feature carousel card
- Spans 2 columns (about 670×466px), fully rounded ends (`border-radius: 999px`).
- Centred product photo on the wine gradient.
- Title and two-line description centred near the bottom, in `surface` colour.
- Thin left and right arrows inset about 24px.

### Product card
- Square image (1:1, 316px) on `tile`, product centred. Lifestyle photos fill the square.
- 24px gap, then title; then description (2 lines); then price.
- First-row cards show all three. Second-row cards show titles; the rest is cut off in the mockup.

### Buttons
| Type | Style |
|---|---|
| Primary | `action` background, `surface` text, height 52px, pill |
| Light (on photo) | `surface` background, `ink` text, height 52px, pill |
| Wishlist | 52px circle, `tile` background, heart outline |
| Text link | "What's my size", underlined |
| Carousel arrow | Thin arrow, no background, hit area at least 44px |

### Size chips
- Pill, height 40px, horizontal padding 16px, gap 4–8px.
- Unselected: `tile` background. Selected: `action` background, light text.
- Options: 15.5, 16 (selected), 16.5, 17 mm.

### Specification list
- Rows about 52px high with a 1px divider.
- Label left (400), value right (600).

### Breadcrumb
`Collections > Fluidity Collection > Rings`, muted, with chevrons.

## 6. Screens

### 6.1 Catalogue
1. Header.
2. Row 1: feature card (2 columns) + 2 product cards.
3. Row 2: 4 product cards.

| Product | Price | Description |
|---|---|---|
| Modern Baroque (feature) | n/a | Celebrating natural imperfection. Baroque pearls fused with fluid, sculptural metal. |
| Aura Drops | $240.00 | Featherlight volume. Catches the light and beautifully frames the neckline. |
| Fluidity Ring | $185.00 | A sculptural ring with an organic silhouette, inspired by the motion of molten silver. |
| Liquid Void Ring | not shown | not shown |
| Fluidity Pendant | not shown | not shown |
| The Morph Ring | not shown | not shown |
| Liquid Hoops | not shown | not shown |

### 6.2 Hero
- Full-bleed photo below the header (about 1440×920px): close-up of a face and hand wearing sculptural rings.
- Bottom left: "**Sculptural**" (serif italic) over "elegance" (light sans).
- Bottom right (about 216px wide): "Explore statement pieces where avant-garde design meets flawless craftsmanship." and a **Discover More** button.
- Add a soft dark bottom gradient if text contrast needs it **(proposed)**.

### 6.3 Product detail
Two columns: gallery about 790px, details about 522px, gap about 48px.

**Gallery:** main image about 790×676px with arrows; 3 thumbnails below, equal width, about 16px gap. The selected thumbnail has a 2px dark border.

**Details, top to bottom:**
1. Breadcrumb
2. Title "The Liquid Duo Set" (2 lines), wishlist button on the right
3. Description: "This curated set features two distinct expressions of fluid metal: a bold, sculptural band and a delicate, winding thread ring. Wear them stacked for a dynamic look, or style them across both hands for minimalist elegance."
4. Size label, "What's my size" link, chips
5. Specifications:
   - Material: 925 Sterling Silver
   - Finish: High-Gloss Polish
   - Plating: Rhodium (Tarnish-Resistant)
   - Silhouette: Organic & Asymmetrical
   - Set Includes: 1 Solid Band, 1 Winding Ring
   - Style: Contemporary Minimalist
6. Price $285.00 and **Add to Cart** button (fills remaining width)

## 7. Interaction and states (proposed)

| Element | Behaviour |
|---|---|
| Nav links | Underline on hover |
| Product card | Image scales to 1.03 over 300ms |
| Buttons | Slight lighten or darken on hover, 200ms |
| Carousel | Slide or fade, 400ms, swipe on touch |
| Wishlist | Heart fills when saved |
| Focus | 2px `ink` outline, 2px offset; light outline on dark images |
| Unavailable size | Struck through, disabled |

Respect `prefers-reduced-motion`.

## 8. Responsive rules (proposed)

| Width | Changes |
|---|---|
| 1200px and up | As designed; grid scales fluidly |
| 768–1199px | 2-column grid, feature card full width, nav collapses to menu, product page stacks |
| Below 768px | 2-column product grid, 16px padding, hero title about 44px, feature card radius 32px, full-width Add to Cart |

## 9. Accessibility notes

- `#928E8F` on `#F4F0F1` is under 4.5:1. Use `#6F6A6B` for small muted text.
- Give icon buttons and arrows accessible labels.
- Build size chips as a radio group.
- Write descriptive alt text for product images.

## 10. Assets needed

The mockup is flat, so get original files for:
- Feature photo (pearls on shell)
- 6 product images, matching background and lighting
- The Morph Ring model photo
- Hero photo
- 3 product gallery photos

## 11. CSS starter

```css
:root {
  --color-canvas: #CFC3C3;
  --color-surface: #F4F0F1;
  --color-tile: #EDE7E7;
  --color-ink: #090506;
  --color-action: #181212;
  --color-text-secondary: #575354;
  --color-text-muted: #6F6A6B; /* accessible version */
  --color-divider: #DDD6D7;
  --color-wine: #4F1D26;
  --color-wine-deep: #370003;
  --color-hero-dark: #100708;

  --font-display: "Noto Serif Display", Georgia, serif;
  --font-body: "Inter", system-ui, sans-serif;

  --page-padding: 40px;
  --grid-gap: 32px;
  --radius-pill: 999px;
}
```
