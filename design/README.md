# Tweezr Brochure Design Assets

## Files

| File | Description |
|---|---|
| `brochure-front.svg` | Front page — Team, approaches, value proposition |
| `brochure-back.svg` | Back page — Stats, deployment, product features |

## Brand Design Tokens

### Color Palette

| Name | Hex | Usage |
|---|---|---|
| Sage Light | `#dce7de` | Primary background (light sections) |
| Sage Medium | `#c5d5c8` | Background gradient darker end |
| Dark Teal | `#1a2e2a` | Dark panel backgrounds |
| Card Dark | `#1e3330` | Card backgrounds on light sections |
| Accent Green | `#3ecf6a` | Highlights, role titles, accent lines |
| Text Dark | `#1a1a1a` | Primary body text on light backgrounds |
| Text White | `#ffffff` | Primary text on dark backgrounds |
| Text Muted | `#94a3b8` | Secondary text on dark backgrounds |
| Divider | `#a3b5a6` | Horizontal rule separators |

### Typography

| Role | Font | Weight | Size |
|---|---|---|---|
| Page Header | Inter, system-ui, sans-serif | 800 | 36-40px |
| Section Header | Inter, system-ui, sans-serif | 700 | 24-28px |
| Name / Stat | Inter, system-ui, sans-serif | 700 | 22-26px |
| Role / Subtitle | Inter, system-ui, sans-serif | 500 | 16-18px |
| Body | Inter, system-ui, sans-serif | 400 | 14-16px |
| Logo Text (tweezr) | Custom / Inter | 300 | 32-36px (letter-spacing: 0.3em) |

### Layout

- **Format:** Landscape, 1500x1000px viewport per page
- **Front page:** Three columns (~30% / ~37% / ~33%)
- **Back page:** Two columns (~35% / ~65%)
- **Border radius:** 12px on cards, 8px on screenshots
- **Spacing:** 24px standard padding, 16px between elements

### Assets That Need External Replacement

The SVGs use **placeholder areas** for content that requires raster assets:

1. **Team photos** — Circle placeholders with initials (replace with actual headshot PNGs/JPGs)
2. **Company logos** — Text representations (replace with actual logo SVGs)
3. **Product screenshots** — Dark rectangles with labels (replace with actual UI captures)
4. **Network graph** — Simplified geometric version (replace with actual visualization export)

To replace placeholders: find elements with `data-placeholder="true"` attribute in the SVG source.

### Tweezr Logo

The tweezr wordmark uses:
- Letter-spacing: `0.3em`
- Font-weight: 300 (light)
- A tilde/swoosh glyph above the first `e` (represented as `~` curve path in SVG)
- Dark version on light backgrounds, white version on dark backgrounds
