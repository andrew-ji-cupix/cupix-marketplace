---
name: figma-tokens
description: Extract design tokens (colors, typography, spacing) from Figma
triggers:
  - type: keyword
    keywords:
      - /figma-tokens
      - /design-tokens
      - /extract-tokens
---

# Figma Tokens Skill

You have been asked to extract design tokens from a Figma design.

## Instructions

1. Analyze the Figma design for design system elements
2. Extract and categorize all tokens
3. Generate token files in appropriate format
4. Provide usage examples

## Token Categories

### Colors
```typescript
export const colors = {
  primary: {
    main: '#1976d2',
    light: '#42a5f5',
    dark: '#1565c0',
    contrastText: '#ffffff',
  },
  secondary: {
    main: '#9c27b0',
    light: '#ba68c8',
    dark: '#7b1fa2',
    contrastText: '#ffffff',
  },
  background: {
    default: '#ffffff',
    paper: '#f5f5f5',
  },
  text: {
    primary: '#212121',
    secondary: '#757575',
    disabled: '#bdbdbd',
  },
};
```

### Typography
```typescript
export const typography = {
  fontFamily: {
    primary: '"Inter", "Helvetica", "Arial", sans-serif',
    mono: '"Fira Code", monospace',
  },
  fontSize: {
    xs: '0.75rem',    // 12px
    sm: '0.875rem',   // 14px
    md: '1rem',       // 16px
    lg: '1.125rem',   // 18px
    xl: '1.25rem',    // 20px
    '2xl': '1.5rem',  // 24px
    '3xl': '2rem',    // 32px
  },
  fontWeight: {
    regular: 400,
    medium: 500,
    semibold: 600,
    bold: 700,
  },
  lineHeight: {
    tight: 1.25,
    normal: 1.5,
    relaxed: 1.75,
  },
};
```

### Spacing
```typescript
export const spacing = {
  0: '0',
  1: '0.25rem',  // 4px
  2: '0.5rem',   // 8px
  3: '0.75rem',  // 12px
  4: '1rem',     // 16px
  5: '1.25rem',  // 20px
  6: '1.5rem',   // 24px
  8: '2rem',     // 32px
  10: '2.5rem', // 40px
  12: '3rem',   // 48px
};
```

### Shadows
```typescript
export const shadows = {
  sm: '0 1px 2px 0 rgba(0, 0, 0, 0.05)',
  md: '0 4px 6px -1px rgba(0, 0, 0, 0.1)',
  lg: '0 10px 15px -3px rgba(0, 0, 0, 0.1)',
  xl: '0 20px 25px -5px rgba(0, 0, 0, 0.1)',
};
```

### Border Radius
```typescript
export const borderRadius = {
  none: '0',
  sm: '0.125rem',  // 2px
  md: '0.375rem',  // 6px
  lg: '0.5rem',    // 8px
  xl: '0.75rem',   // 12px
  full: '9999px',
};
```

## Output Formats

Generate tokens in formats based on project needs:
- TypeScript/JavaScript constants
- CSS custom properties (variables)
- SCSS variables
- JSON (for design token tools)

## CSS Variables Example

```css
:root {
  /* Colors */
  --color-primary: #1976d2;
  --color-secondary: #9c27b0;

  /* Typography */
  --font-family-primary: 'Inter', sans-serif;
  --font-size-md: 1rem;

  /* Spacing */
  --spacing-4: 1rem;

  /* Shadows */
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}
```
