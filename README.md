# make2ui

Convert Figma Make exports to clean React + MUI component libraries.

## Overview

make2ui is a monorepo that provides tools to transform Figma Make React/TSX exports into clean, production-ready React components using Material-UI (MUI). It includes a component library, wireframe theme, CLI tools, and Storybook for development.

## Structure

```
make2ui/
├── packages/
│   ├── ui/                 # React + MUI component library
│   ├── ui-wireframe/       # Wireframe theme for prototyping
│   └── codemods/           # Code generation templates
├── tools/
│   └── cli/                # CLI for scanning and mapping
├── apps/
│   └── storybook/          # Component documentation
└── tests/
    └── smoke/              # E2E tests
```

## Quick Start

```bash
# Install dependencies
pnpm i

# Build all packages
pnpm -w build

# Start Storybook
pnpm dev:sb

# Run tests
pnpm test:e2e

# Use CLI
pnpm cli -- scan ./examples/make-app
pnpm cli -- map --config tools/cli/mapping.example.json
```

## Requirements

- Node.js >=18
- pnpm package manager

## Development

Each package can be developed independently. The monorepo uses pnpm workspaces for dependency management and TypeScript project references for fast builds.

## License

MIT
