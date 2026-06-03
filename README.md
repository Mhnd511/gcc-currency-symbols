# GCC Currency Font

A lightweight open-source web font containing the **official currency symbols** for Gulf Cooperation Council (GCC) countries — ready to use today, before Unicode 18.0 ships in September 2026.

| Currency | Country | Code | PUA Codepoint | Future Unicode |
|---|---|---|---|---|
| Omani Rial | 🇴🇲 Oman | OMR | `U+E001` | `U+20C4` (Unicode 18, Sept 2026) |
| UAE Dirham | 🇦🇪 UAE | AED | `U+E002` | `U+20C3` (Unicode 18, Sept 2026) |
| Saudi Riyal | 🇸🇦 Saudi Arabia | SAR | `U+E003` | — |

All symbols are sourced from their official central bank SVG releases. The font is built in three weights — **Light**, **Regular**, and **Bold** — each under **1.2KB** as WOFF2.

---

## Files

```
fonts/
├── GCCCurrencyFont-Light.woff2     # ~1.1KB
├── GCCCurrencyFont-Light.otf
├── GCCCurrencyFont-Regular.woff2   # ~1.1KB
├── GCCCurrencyFont-Regular.otf
├── GCCCurrencyFont-Bold.woff2      # ~1.1KB
└── GCCCurrencyFont-Bold.otf
```

---

## Quick Start

### 1. Self-host the fonts

Copy the `.woff2` files into your project's public fonts directory, e.g. `/public/fonts/`.

### 2. Declare the `@font-face` rules

```css
@font-face {
  font-family: "GCCCurrencyFont";
  font-weight: 300;
  src: url("/fonts/GCCCurrencyFont-Light.woff2") format("woff2");
  font-display: swap;
}

@font-face {
  font-family: "GCCCurrencyFont";
  font-weight: 400;
  src: url("/fonts/GCCCurrencyFont-Regular.woff2") format("woff2");
  font-display: swap;
}

@font-face {
  font-family: "GCCCurrencyFont";
  font-weight: 700;
  src: url("/fonts/GCCCurrencyFont-Bold.woff2") format("woff2");
  font-display: swap;
}
```

### 3. Use in HTML

Each symbol is an empty `<span>` with the currency font applied and the correct character code:

```html
<!-- Omani Rial (OMR) -->
<span style="font-family: GCCCurrencyFont;">&#xE001;</span> 522.000

<!-- UAE Dirham (AED) -->
<span style="font-family: GCCCurrencyFont;">&#xE002;</span> 3,499.00

<!-- Saudi Riyal (SAR) -->
<span style="font-family: GCCCurrencyFont;">&#xE003;</span> 5,999.00
```

---

## Usage by Framework

### Plain HTML / CSS

```html
<style>
  .currency { font-family: "GCCCurrencyFont"; font-weight: 700; }
</style>

<p>
  <span class="currency">&#xE001;</span> 522.000
</p>
```

### React / Next.js

```tsx
// components/CurrencySymbol.tsx
const SYMBOLS: Record<string, string> = {
  OMR: "\uE001",
  AED: "\uE002",
  SAR: "\uE003",
};

interface Props {
  currency: "OMR" | "AED" | "SAR";
  className?: string;
}

export function CurrencySymbol({ currency, className }: Props) {
  return (
    <span
      className={className}
      style={{ fontFamily: "GCCCurrencyFont" }}
      aria-label={currency}
    >
      {SYMBOLS[currency]}
    </span>
  );
}

// Usage
<CurrencySymbol currency="OMR" /> 522.000
<CurrencySymbol currency="AED" /> 3,499.00
<CurrencySymbol currency="SAR" /> 5,999.00
```

### Next.js with `@font-face` in `globals.css`

```css
/* app/globals.css */
@font-face {
  font-family: "GCCCurrencyFont";
  font-weight: 300;
  src: url("/fonts/GCCCurrencyFont-Light.woff2") format("woff2");
  font-display: swap;
}
@font-face {
  font-family: "GCCCurrencyFont";
  font-weight: 400;
  src: url("/fonts/GCCCurrencyFont-Regular.woff2") format("woff2");
  font-display: swap;
}
@font-face {
  font-family: "GCCCurrencyFont";
  font-weight: 700;
  src: url("/fonts/GCCCurrencyFont-Bold.woff2") format("woff2");
  font-display: swap;
}
```

> **Cloudflare Pages / Edge runtime note:** Avoid `next/font` for self-hosted fonts on the edge — plain CSS `@font-face` in `globals.css` works perfectly and is fully edge-compatible. Font files in `/public` are served directly from Cloudflare's CDN with zero latency.

### Tailwind CSS

Add a custom font-family utility in `tailwind.config.js`:

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      fontFamily: {
        gcc: ["GCCCurrencyFont", "sans-serif"],
      },
    },
  },
};
```

Then use:

```html
<span class="font-gcc font-bold">&#xE001;</span> 522.000
<span class="font-gcc font-bold">&#xE002;</span> 3,499.00
<span class="font-gcc font-bold">&#xE003;</span> 5,999.00
```

### Vue / Nuxt

```vue
<template>
  <span>
    <span class="gcc-symbol">{{ symbol }}</span>
    {{ amount }}
  </span>
</template>

<script setup lang="ts">
const symbols = { OMR: "\uE001", AED: "\uE002", SAR: "\uE003" };
const props = defineProps<{ currency: "OMR" | "AED" | "SAR"; amount: string }>();
const symbol = computed(() => symbols[props.currency]);
</script>

<style scoped>
.gcc-symbol { font-family: "GCCCurrencyFont"; }
</style>
```

---

## Codepoint Reference

| Currency | HTML Entity | JS String | CSS `content` | Future Unicode |
|---|---|---|---|---|
| OMR — Omani Rial | `&#xE001;` | `"\uE001"` | `"\E001"` | `&#x20C4;` (Sept 2026) |
| AED — UAE Dirham | `&#xE002;` | `"\uE002"` | `"\E002"` | `&#x20C3;` (Sept 2026) |
| SAR — Saudi Riyal | `&#xE003;` | `"\uE003"` | `"\E003"` | — |

### Migrating to Unicode 18.0 (September 2026)

When Unicode 18.0 ships, OMR (`U+20C4`) and AED (`U+20C3`) will be natively supported in system fonts. To migrate:

1. The font already maps both the PUA codepoint **and** the future Unicode codepoint to the same glyph — so `&#x20C4;` works today with this font
2. Once system fonts catch up, simply remove the `font-family: GCCCurrencyFont` rule and the characters will render natively

---

## Accessibility

Always include an `aria-label` on the currency symbol span so screen readers announce the currency name correctly:

```html
<span style="font-family: GCCCurrencyFont;" aria-label="Omani Rial">&#xE001;</span>
```

Or use `aria-hidden` on the symbol and place the currency code in a visually hidden element:

```html
<span style="font-family: GCCCurrencyFont;" aria-hidden="true">&#xE001;</span>
<span class="sr-only">OMR</span>
522.000
```

---

## Sources

The SVG paths used to generate this font are sourced from official central bank releases:

- **Omani Rial (OMR)** — Central Bank of Oman, announced 19 November 2025. [cbo.gov.om](https://cbo.gov.om/omrsymbol)
- **UAE Dirham (AED)** — Central Bank of the UAE, announced 27 March 2025.
- **Saudi Riyal (SAR)** — Saudi Central Bank (SAMA).

---

## Contributing

Additional GCC currencies (Bahraini Dinar BHD, Kuwaiti Dinar KWD, Qatari Riyal QAR) are welcome. Open a PR with the official SVG file from the relevant central bank and the font will be rebuilt to include it.

---

## License

Font glyphs are derived from official central bank SVG assets. This repository and the build tooling are released under the **MIT License**.
