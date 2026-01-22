# fe-figma-design

A plugin to build prototypes from Figma designs.

## Description

This plugin helps frontend developers convert Figma designs into working code. It provides intelligent analysis of Figma designs and generates React/TypeScript components with proper styling.

## Installation

```bash
claude plugin install cupix/fe-figma-design
```

## Prerequisites

- Figma API access token (set as `FIGMA_ACCESS_TOKEN` environment variable)
- Figma MCP server configured (optional, for direct API access)

## Usage

### Skills

| Skill | Description |
|-------|-------------|
| `/figma-analyze` | Analyze a Figma design and extract component structure |
| `/figma-to-code` | Convert Figma design to React/TypeScript code |
| `/figma-tokens` | Extract design tokens (colors, typography, spacing) |

### Examples

```
/figma-analyze https://www.figma.com/file/xxx/Design-Name
/figma-to-code https://www.figma.com/file/xxx/Design-Name?node-id=123
/figma-tokens https://www.figma.com/file/xxx/Design-Name
```

## Structure

```
fe-figma-design/
├── README.md
├── agents/
│   └── figma-to-code-agent.md
└── skills/
    ├── figma-analyze.md
    ├── figma-to-code.md
    └── figma-tokens.md
```

## Agents

- `figma-to-code-agent` - An intelligent agent that converts Figma designs to production-ready code

## Features

- Component structure analysis
- Design token extraction
- React/TypeScript code generation
- MUI/styled-components support
- Responsive layout detection
- Auto-layout to Flexbox conversion
- Asset export guidance

## Supported Frameworks

- React with TypeScript
- MUI (Material-UI)
- styled-components
- Tailwind CSS
- CSS Modules

## License

MIT
