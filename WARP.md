# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Overview

This is a **Quartz v4** site — a static site generator for publishing digital gardens/notes. Content is written in Markdown in the `content/` directory and transformed through a plugin pipeline into a static HTML site.

## Commands

```bash
# Development server with hot reload
npx quartz build --serve

# Build for production (outputs to public/)
npx quartz build

# Type check and format check
npm run check

# Format code
npm run format

# Run tests
npm run test

# Update Quartz from upstream
npx quartz update

# Sync to GitHub (commit + push)
npx quartz sync
```

### Build Options

```bash
npx quartz build --serve          # Start dev server (port 8080)
npx quartz build --serve -p 3000  # Custom port
npx quartz build -d ./my-content  # Custom content directory
npx quartz build -o ./dist        # Custom output directory
npx quartz build --verbose        # Verbose logging
```

## Architecture

### Plugin System

Quartz uses three types of plugins configured in `quartz.config.ts`:

- **Transformers** (`quartz/plugins/transformers/`): Process markdown content (frontmatter, syntax highlighting, links, LaTeX, etc.)
- **Filters** (`quartz/plugins/filters/`): Decide which content to publish (e.g., `RemoveDrafts`)
- **Emitters** (`quartz/plugins/emitters/`): Generate output files (HTML pages, RSS, sitemap, assets)

### Component System

Components in `quartz/components/` are Preact components with optional:
- `css`: Stylesheet (imported as string)
- `beforeDOMLoaded`: Script run before DOM ready
- `afterDOMLoaded`: Script run after DOM ready

Layout is configured in `quartz.layout.ts` using `sharedPageComponents` (all pages), `defaultContentPageLayout` (single notes), and `defaultListPageLayout` (tag/folder listings).

### Build Pipeline

1. `quartz/build.ts` orchestrates the build
2. `quartz/processors/parse.ts` parses markdown using unified/remark/rehype
3. `quartz/processors/filter.ts` applies filter plugins
4. `quartz/processors/emit.ts` generates output via emitter plugins

### Key Configuration Files

- `quartz.config.ts`: Site config (title, theme, plugins, analytics)
- `quartz.layout.ts`: Page layout component arrangement
- `quartz/cfg.ts`: TypeScript types for configuration

## Creating Custom Plugins

### Transformer Plugin

```typescript path=null start=null
import { QuartzTransformerPlugin } from "../types"

export const MyTransformer: QuartzTransformerPlugin = () => ({
  name: "MyTransformer",
  markdownPlugins() { return [] },  // remark plugins
  htmlPlugins() { return [] },      // rehype plugins
})
```

### Emitter Plugin

```typescript path=null start=null
import { QuartzEmitterPlugin } from "../types"

export const MyEmitter: QuartzEmitterPlugin = () => ({
  name: "MyEmitter",
  async emit(ctx, content, resources) {
    // Generate files, return array of FilePaths written
    return []
  },
  getQuartzComponents() { return [] },
})
```

## Content

- Markdown files go in `content/`
- Frontmatter supports: `title`, `date`, `tags`, `draft`, `description`, `aliases`
- Files with `draft: true` are excluded by default
- Obsidian-flavored markdown is supported (wikilinks, callouts, etc.)
