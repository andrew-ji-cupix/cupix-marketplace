---
name: figma-analyze
description: Analyze a Figma design and extract component structure
triggers:
  - type: keyword
    keywords:
      - /figma-analyze
      - /analyze-figma
      - /figma-inspect
---

# Figma Analyze Skill

You have been asked to analyze a Figma design.

## Instructions

1. Parse the Figma URL to extract file key and node ID
2. Fetch design data using Figma API (if MCP available) or ask user to provide design details
3. Analyze the design structure
4. Present findings in a structured format

## URL Parsing

```
https://www.figma.com/file/{file_key}/{file_name}?node-id={node_id}
https://www.figma.com/design/{file_key}/{file_name}?node-id={node_id}
```

## Analysis Output

### Component Structure
```
├── Header
│   ├── Logo
│   ├── Navigation
│   └── UserMenu
├── MainContent
│   ├── Sidebar
│   └── ContentArea
└── Footer
```

### Design Tokens
- **Colors**: Primary, secondary, background, text colors
- **Typography**: Font families, sizes, weights, line heights
- **Spacing**: Padding, margins, gaps
- **Border Radius**: Corner radius values
- **Shadows**: Box shadow definitions

### Layout Analysis
- Container type (Frame, Auto-layout)
- Direction (horizontal/vertical)
- Alignment and distribution
- Responsive behavior

## Questions to Ask

If Figma API is not available:
1. Can you describe the main sections of the design?
2. What are the primary colors used?
3. Is this a mobile, tablet, or desktop design?
4. Are there any interactive elements (buttons, forms)?

## Output Format

Provide analysis as:
1. Visual hierarchy diagram
2. Component breakdown table
3. Design token list
4. Implementation recommendations
