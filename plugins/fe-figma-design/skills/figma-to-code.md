---
name: figma-to-code
description: Convert Figma design to React/TypeScript code
triggers:
  - type: keyword
    keywords:
      - /figma-to-code
      - /figma-code
      - /design-to-code
---

# Figma to Code Skill

You have been asked to convert a Figma design to code.

## Instructions

1. Analyze the Figma design (use `/figma-analyze` internally if needed)
2. Check project's existing patterns and styling approach
3. Generate component code following project conventions
4. Create necessary style files
5. Export reusable design tokens

## Pre-Generation Checklist

- [ ] Identify styling library (MUI, styled-components, Tailwind, CSS Modules)
- [ ] Check existing component patterns
- [ ] Determine file structure convention
- [ ] Identify shared components to reuse

## Code Generation

### React Component Template

```tsx
import React from 'react';
import { ComponentNameProps } from './ComponentName.types';
import * as S from './ComponentName.styles';

export const ComponentName: React.FC<ComponentNameProps> = ({
  // props
}) => {
  return (
    <S.Container>
      {/* component content */}
    </S.Container>
  );
};
```

### Types Template

```tsx
export interface ComponentNameProps {
  className?: string;
  children?: React.ReactNode;
}
```

### Styles Template (styled-components)

```tsx
import styled from 'styled-components';

export const Container = styled.div`
  display: flex;
  flex-direction: column;
  padding: 16px;
`;
```

## Figma to CSS Mapping

| Figma Property | CSS Property |
|----------------|--------------|
| Auto-layout horizontal | `display: flex; flex-direction: row;` |
| Auto-layout vertical | `display: flex; flex-direction: column;` |
| Gap | `gap: Xpx;` |
| Padding | `padding: Xpx;` |
| Corner radius | `border-radius: Xpx;` |
| Fill (solid) | `background-color: #XXX;` |
| Drop shadow | `box-shadow: X Y blur spread color;` |

## Responsive Considerations

- Use relative units (rem, %) where appropriate
- Implement breakpoints for different screen sizes
- Use CSS Grid or Flexbox for layouts
- Consider mobile-first approach
