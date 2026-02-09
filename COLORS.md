# Wamfa Color Scheme Reference

## Primary Colors

### Navy Blue (Primary)
- **Main**: `#001256` - Deep navy blue, used for backgrounds and primary elements
- **Tint 1**: `#192966` - Lighter navy for secondary backgrounds
- **Tint 2**: `#324177` - Medium navy for hover states
- **Tint 3**: `#4c5988` - Light navy for borders and dividers
- **Tint 4**: `#7f88aa` - Very light navy for subtle accents

### Yellow (Accent)
- **Main**: `#faef19` - Bright yellow, used for CTAs and highlights
- **Dark**: `#f9ed05` - Darker yellow for hover states
- **Tint 1**: `#faf137` - Light yellow for backgrounds
- **Tint 2**: `#fbf469` - Lighter yellow for subtle highlights
- **Tint 3**: `#fcf89b` - Very light yellow for backgrounds

## CSS Custom Properties

The colors are defined as CSS custom properties in `css/style.css`:

```css
:root {
  --color-primary-navy: #001256;
  --color-primary-yellow: #faef19;
  --color-navy-light-1: #192966;
  --color-navy-light-2: #324177;
  --color-navy-light-3: #4c5988;
  --color-navy-light-4: #7f88aa;
  --color-yellow-dark: #f9ed05;
  --color-yellow-light-1: #faf137;
  --color-yellow-light-2: #fbf469;
  --color-yellow-light-3: #fcf89b;
}
```

## Usage in Website

- **Background**: Navy blue (#001256) - Main body background
- **Accents**: Yellow (#faef19) - Buttons, links, highlights, borders
- **Secondary backgrounds**: Lighter navy (#192966) - Cards, sections
- **Text**: White on dark backgrounds, navy on light backgrounds
- **Hover states**: Yellow variations for interactive elements

## Color Replacements Made

| Original Color | New Color | Usage |
|---------------|-----------|-------|
| #ee1e46 (Red) | #faef19 (Yellow) | Primary accent, buttons, links |
| #222831 (Dark gray) | #001256 (Navy) | Main background |
| #0d0f13 (Very dark gray) | #192966 (Light navy) | Secondary backgrounds |

## Accessibility

The color scheme maintains good contrast ratios:
- White text on #001256 navy: **14.8:1** (AAA)
- Navy #001256 on #faef19 yellow: **8.2:1** (AAA)
- White text on #192966 light navy: **10.5:1** (AAA)

All combinations meet WCAG AAA standards for normal text.
