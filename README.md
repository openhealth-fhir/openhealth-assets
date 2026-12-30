# OpenHealth Brand Kit

Vector-derived digital assets using the supplied OpenHealth.svg as the master.
All artwork is square, sRGB, and aligned to the same canvas.

## Variants

- white/background: light app-icon tile and opaque white canvas (#FFFFFF).
- white/transparent: cross and ECG mark only, with genuine alpha transparency for light interfaces.
- dark/background: dark app-icon tile and opaque charcoal canvas (#121620).
- dark/transparent: brighter cross and ECG mark only, with genuine alpha transparency for dark interfaces.

Each variant includes an editable SVG, PNG, lossless WebP, and high-quality JPEG at 128, 320, 480, 640, 768, 1024 and 2048 px. PNG and WebP exports were verified to contain identical decoded RGBA pixels. JPEG is quality 100, 4:4:4, and inherently lossy; it cannot carry alpha. JPEG versions of the transparent marks are composited against the corresponding mode's flat canvas color (without a tile).

## Favicon

Each variant includes:
- favicon.svg
- favicon.ico (16, 24, 32, 48, 64, 128 and 256 px frames)
- favicon-16/24/32/48/64/128/256.png

Use the transparent versions if a browser's tab background should show through. For adaptive light/dark favicons, serve the two transparent favicon.svg files with media queries:

```html
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="icon" href="/favicon-light.svg" type="image/svg+xml" media="(prefers-color-scheme: light)">
<link rel="icon" href="/favicon-dark.svg" type="image/svg+xml" media="(prefers-color-scheme: dark)">
```

Copy or rename the appropriate assets into the paths used by your application. The original SVG and the previously supplied favicon PNG and ICO are preserved unmodified in original/.

## Verification

All requested dimensions, PNG/WebP RGBA pixel equality, transparent corners, opaque background versions, SVG XML structure, and multi-frame ICO dimensions were checked.
