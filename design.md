# Sequoia A-Frame Nirvana — Design System

## Aesthetic Direction
**Organic Luxury / Nature-Refined** — The design evokes the feeling of a premium outdoor lifestyle magazine. Warm, inviting, and sophisticated, but grounded in nature. The iconic A-frame silhouette is a recurring motif. Every design decision should feel intentional, unhurried, and connected to the forest setting.

---

## Brand Identity

### Logo
- A-frame triangle SVG (double-nested triangles, outer solid, inner at 50% opacity)
- Text: "Sequoia Nirvana" in Cormorant font, weight 500
- Light variant (cream on dark backgrounds) and dark variant (charcoal on light backgrounds)

### Tagline
"Modern + Views + Hot Tub" (property-specific)
"A modern A-frame cabin retreat nestled in the Sierra Nevada foothills" (descriptive)

---

## Color Palette

| Token                    | Hex       | Usage                                      |
|--------------------------|-----------|---------------------------------------------|
| `--color-forest-deep`    | `#131F13` | Darkest bg, footer, services section        |
| `--color-forest`         | `#1B2B1B` | Primary dark tone, nav bg when scrolled     |
| `--color-forest-mid`     | `#2D452D` | Dark accents, hover states                  |
| `--color-forest-light`   | `#3D5C3D` | Secondary green accents                     |
| `--color-sage`           | `#7A9A6D` | List bullets, subtle green markers          |
| `--color-gold`           | `#C8A96E` | Primary accent — CTAs, highlights, borders  |
| `--color-gold-light`     | `#D4BC8A` | Gold on dark backgrounds                    |
| `--color-gold-dark`      | `#A88B4A` | Gold on light backgrounds, text accents     |
| `--color-cream`          | `#FAF7F2` | Primary light background                    |
| `--color-cream-dark`     | `#EDE8DF` | Secondary light bg, borders, dividers       |
| `--color-warm-white`     | `#FDFCFA` | Alternating section backgrounds             |
| `--color-charcoal`       | `#2C2C2C` | Headings, strong text                       |
| `--color-text`           | `#3A3A3A` | Body text on light backgrounds              |
| `--color-text-light`     | `#6B6B6B` | Secondary text, descriptions                |
| `--color-text-on-dark`   | `#E8E4DC` | Body text on dark backgrounds               |

### Color Rules
- **Never** use pure white (`#FFFFFF`) as a background — always use cream/warm-white variants
- **Never** use pure black (`#000000`) — use forest-deep or charcoal
- Gold is the primary accent — use it sparingly for maximum impact (CTAs, section borders, highlights)
- Dark sections use forest-deep with subtle radial gradient overlays for depth
- Alternate between cream and warm-white for consecutive light sections

---

## Typography

### Fonts
- **Display / Headings:** `Cormorant` (Google Fonts) — elegant serif with personality
- **Body / UI:** `Jost` (Google Fonts) — geometric, clean, modern sans-serif

### Type Scale
| Element               | Font       | Size                        | Weight | Other                   |
|-----------------------|------------|-----------------------------|--------|-------------------------|
| Hero title            | Cormorant  | `clamp(3rem, 10vw, 7rem)`   | 300    | Line-height: 1.05       |
| Section heading       | Cormorant  | `clamp(2rem, 5vw, 3.2rem)`  | 400    | Line-height: 1.15       |
| Card heading          | Cormorant  | `1.3rem`                    | 500    |                         |
| Section label         | Jost       | `0.75rem`                   | 500    | Uppercase, 0.2em spacing|
| Body text             | Jost       | `1rem` / `16px`             | 300    | Line-height: 1.7        |
| Button text           | Jost       | `0.85rem`                   | 500    | Uppercase, 0.1em spacing|
| Small/meta text       | Jost       | `0.82rem`                   | 400    |                         |

### Typography Rules
- Headings are always Cormorant — never use Jost for headings
- Body is always Jost weight 300 — use 400/500 for emphasis, never bold (700)
- Section labels are always uppercase Jost with wide letter-spacing
- Use italic Cormorant sparingly for accent text (like "A-Frame" in the hero)

---

## Spacing & Layout

### Container
- Max width: `1280px`
- Side padding: `24px` (desktop), `20px` (mobile)

### Section Spacing
- Standard section padding: `120px 0` (desktop), scaled down on mobile
- Between elements within sections: multiples of `8px` (8, 16, 24, 32, 48, 60, 80)

### Grid Patterns
- **4-column:** Experience cards, amenity groups
- **3-column:** Service cards
- **2-column:** Guide cards, about layout, guide content sections
- **1-column:** Hero, booking, FAQ, footer brand section
- Gap: `24-48px` depending on content density

---

## Components

### Buttons
- **Primary:** Gold background, forest-deep text, uppercase, no border-radius
- **Ghost:** Transparent with white/cream border, for use on dark backgrounds
- Hover: subtle translateY(-2px) with box-shadow
- Border-radius: `0` (sharp, architectural — matches A-frame aesthetic)

### Cards
- Background: warm-white or transparent on dark sections
- Border: 1px solid cream-dark (light) or white at 8% opacity (dark)
- Border-radius: `2px` (nearly sharp)
- Hover: translateY(-4px) with enhanced shadow
- Image aspect ratios: `3:4` (experience cards), `16:9` (guide cards)

### Section Labels
- Always appear above section headings
- Gold-dark on light backgrounds, gold-light on dark backgrounds
- Format: uppercase, 0.75rem, weight 500, letter-spacing 0.2em

### Navigation
- Fixed position, transparent on hero, frosted glass on scroll
- Scrolled state: cream bg at 92% opacity with 20px blur
- Mobile: full-screen overlay with centered links
- CTA button in nav with distinct styling

---

## Motion & Animation

### Easing Curves
| Token               | Value                               | Usage                     |
|----------------------|-------------------------------------|---------------------------|
| `--ease-smooth`      | `cubic-bezier(0.25, 0.46, 0.45, 0.94)` | Hover effects, subtle transitions |
| `--ease-out-expo`    | `cubic-bezier(0.16, 1, 0.3, 1)`    | Scroll reveals, page entry |
| `--ease-in-out`      | `cubic-bezier(0.65, 0, 0.35, 1)`   | State transitions          |

### Animation Patterns
- **Scroll reveal:** `opacity: 0 → 1`, `translateY(40px) → 0`, staggered by 0.1s per item
- **Hero entrance:** Staggered fadeUp with 0.2s increments (badge → title lines → subtitle → buttons → stats)
- **Image hover:** `scale(1.03-1.06)` over 0.7s ease-smooth
- **Gallery strip:** Infinite horizontal scroll at 40s/cycle
- **Card hover:** translateY(-4px) with enhanced box-shadow

### Animation Rules
- Never use bounce or elastic easing — keep everything smooth and refined
- Scroll reveals trigger at 15% intersection with -40px root margin
- Reveal once, then unobserve (no re-hiding on scroll up)
- Keep hero load animation total under 2 seconds

---

## Image Guidelines

### Sourcing
- Replace all Unsplash placeholders with actual property photos
- Use WebP format with responsive srcset when possible
- Hero image should be highest quality (1920px wide minimum)

### Treatment
- No filters or overlays on images within cards
- Hero overlay: gradient from forest-deep (40% top → 20% mid → 75% bottom)
- Images in cards use `object-fit: cover` with overflow hidden
- Gallery strip images: 320x220px, no gaps between

### Alt Text
- Always descriptive and specific to the property
- Include location keywords for SEO ("A-frame cabin deck with Sierra Nevada forest views")

---

## SEO Structure

### Schema Markup (JSON-LD)
Three schema types are used:
1. **VacationRental** — Property details, amenities, ratings
2. **LodgingBusiness** — Local business listing for Google Maps
3. **FAQPage** — FAQ section for featured snippets

### Meta Tags
- Unique title and description per page
- Open Graph and Twitter Card tags on all pages
- Canonical URLs on all pages

### Content SEO
- Target keywords: "Sequoia cabin rental", "A-frame cabin California", "Sequoia National Park lodging", "Camp Nelson cabin", "hot tub cabin"
- H1 on every page, semantic H2/H3 hierarchy
- Internal linking between index and guides pages
- Footer contains SEO-rich descriptive text

### Page URLs
- `/` — Main landing page
- `/guides.html` — Area guides (anchors: #sequoia, #trails, #dining, #activities)

---

## Hospitable Integration

### Booking Widget
- Widget URL: `https://booking.hospitable.com/widget/28f3124f/1857922?theme=boutique`
- Embedded as iframe in the booking section
- Dynamic height adjustment via postMessage API
- Property ID: `1857922`, Widget ID: `28f3124f`

### Tracking
- Google Tag Manager: `GTM-TRLMH8PL` (currently commented out — uncomment for production)
- Facebook Pixel: `1229931962475394` (needs to be re-added for production)

---

## File Structure
```
sequoia-nirvana/
├── index.html          # Main landing page
├── guides.html         # Area guides page
├── design.md           # This file — design system reference
├── css/
│   └── styles.css      # All styles (single file for simplicity)
├── js/
│   └── main.js         # Navigation, scroll reveals, carousel, iframe
└── images/             # Property photos (replace Unsplash placeholders)
```

---

## Deployment Notes
- Static site — can be deployed to any hosting (Netlify, Vercel, Cloudflare Pages, etc.)
- No build step required
- Ensure DNS for sequoiaaframe.com points to new hosting
- Set up HTTPS/SSL certificate
- Add proper favicon and apple-touch-icon
- Uncomment GTM and add Facebook Pixel tracking for production
- Replace all Unsplash placeholder images with actual property photos
- Test Hospitable booking widget functionality after deployment
