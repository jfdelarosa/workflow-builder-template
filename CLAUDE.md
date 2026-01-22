# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AI Workflow Builder Template - a visual workflow automation platform built with Next.js 16, React 19, and React Flow. Users build workflows via a node-based drag-and-drop editor, execute them with real integrations (Resend, Linear, Slack, etc.), and can generate TypeScript code from visual workflows.

## Commands

```bash
pnpm dev               # Start dev server (runs discover-plugins automatically)
pnpm build             # Production build (migrations + discover-plugins + next build)
pnpm type-check        # TypeScript compiler check
pnpm check             # Lint check (Ultracite/Biome)
pnpm fix               # Auto-fix linting and formatting
pnpm discover-plugins  # Generate plugin registry and types
pnpm create-plugin     # Interactive wizard for new plugins
pnpm db:generate       # Generate database migrations from schema
pnpm db:push           # Apply migrations to database
pnpm db:studio         # Open Drizzle Studio GUI
pnpm test:e2e          # Run Playwright e2e tests
pnpm test:e2e:ui       # Run tests with Playwright UI
```

**Always use pnpm** - never npm or yarn.

## Before Completing Work

1. Run `pnpm type-check` - fix all type errors
2. Run `pnpm fix` - auto-format and lint
3. Commit only when code passes all checks

## Architecture

### Plugin System

Each integration is a self-contained plugin in `plugins/`:

```
plugins/my-integration/
├── credentials.ts     # Credential type definition
├── icon.tsx           # SVG icon component (or use Lucide)
├── index.ts           # Plugin definition with registerIntegration()
├── test.ts            # Connection test function
└── steps/
    └── action.ts      # Step function with stepHandler
```

- `stepHandler` - Core logic receiving credentials as parameter
- `[action]Step` - Entry point that fetches credentials and wraps with logging
- Run `pnpm discover-plugins` after adding/modifying plugins

### Step Output Format

All plugin steps return:
```typescript
// Success
return { success: true, data: { id: "...", name: "..." } };
// Error
return { success: false, error: { message: "..." } };
```

Template variables like `{{NodeName.firstName}}` automatically unwrap to `data.firstName`.

### State Management

Uses Jotai atoms in `lib/workflow-store.ts`:
- `useAtomValue(atom)` - read only
- `useSetAtom(atom)` - write only
- `useAtom(atom)` - both (only when needed)

### API Architecture

- Use API routes, not server actions
- Use type-safe client from `@/lib/api-client` for all backend calls
- Available: `api.ai.*`, `api.integration.*`, `api.user.*`, `api.workflow.*`

### Database

- Drizzle ORM with PostgreSQL
- Schema in `lib/db/schema.ts`
- Generate migrations: `pnpm db:generate` (never write manual SQL migrations)
- Apply: `pnpm db:push`

## Key Guidelines

- **shadcn/ui**: Always use shadcn components. Add with `pnpm dlx shadcn@latest add <component>`
- **No native dialogs**: Never use `alert()` or `confirm()` - use shadcn AlertDialog or Sonner toasts
- **Plugin steps**: Use `fetch` directly, not SDK client libraries
- **No barrel files**: Don't create index files that re-export
- **Remove unused code**: Delete entirely, don't prefix with underscore
- **React 19**: Use ref as prop (no forwardRef)
- **No emojis**: In code or documentation
- **No file structure diagrams**: In documentation
