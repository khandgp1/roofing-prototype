# 02 — Hero Background Image Visibility Fix

## Problem

The hero background image in `roofer-prototype.html` is effectively invisible. Two compounding CSS bugs cause this:

1. **`filter` on `.hero-bg` created a stacking context** — `filter: brightness(0.38)` caused the element to form its own stacking context, making `z-index: -1` on `.hero-bg::before` relative to `.hero-bg` itself instead of the page. This caused the fallback gradient to render unpredictably over the image.
2. **`brightness(0.38)` was too aggressive** — Even if the stacking context weren't broken, 38% brightness on a photo that already has a dark overlay on top of it results in a near-invisible image.

## Decisions (from interview)

| Question | Decision |
|---|---|
| Image source | Keep existing Unsplash URL |
| Darkening method | Gradient overlay div (separate from the image element) |
| Overlay intensity | Moderate — image clearly recognizable behind text |
| Scope | `roofer-prototype.html` only |

## Proposed Changes

### [`roofer-prototype.html`](../roofer-prototype.html)

#### Step 1 — `.hero-bg`: Remove `filter`, remove broken `::before` pseudo-element ✅ (already done)

The `filter` property has been removed from `.hero-bg`. The `::before` fallback gradient has been removed.

#### Step 2 — `.hero-overlay`: Tune overlay opacity for moderate visibility

The current overlay values after the previous fix are:
```css
rgba(13,17,23,0.97)  0%   ← bottom (fine — grounds text into dark)
rgba(13,17,23,0.65) 45%   ← mid (too heavy)
rgba(13,17,23,0.35) 100%  ← top (still mutes the image)
```

**Target values for "moderate" visibility** (image clearly recognizable, text readable):
```css
rgba(13,17,23,0.95)  0%   ← bottom: solid anchor for text
rgba(13,17,23,0.50) 50%   ← mid: lighter, lets the photo breathe
rgba(13,17,23,0.20) 100%  ← top: image is clearly visible up here
```

## Checklist

- [x] Remove `filter: brightness(0.38) saturate(0.8)` from `.hero-bg`
- [x] Remove `.hero-bg::before` fallback gradient (was fighting the image due to stacking context)
- [ ] Tune `.hero-overlay` gradient stops to "moderate" — image clearly visible, text still readable
- [ ] Open in browser and verify the roofing photo is clearly visible in the hero section

## Verification

Open `roofer-prototype.html` directly in a browser. The hero section should show a recognizable roofing photo (worker on a roof) fading into the dark background behind the headline text.
