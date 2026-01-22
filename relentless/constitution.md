<!-- TEMPLATE_VERSION: 2.1.0 -->
<!-- GENERATED_FROM: .claude/skills/constitution/templates/constitution.md -->

# Project Constitution

**Project:** AI Workflow Builder Template
**Version:** 1.0.0
**Ratified:** 2026-01-21
**Last Amended:** 2026-01-21

---

## Overview

This document defines the governing principles, patterns, and constraints for the AI Workflow Builder Template project. All AI agents and developers MUST follow these guidelines when working on the codebase.

---

## Core Principles

### 1. Pragmatic Testing

**MUST:**
- All critical paths and complex logic MUST have test coverage
- All bug fixes MUST include regression tests
- E2E tests MUST cover user-facing flows
- Tests MUST pass before merging

**SHOULD:**
- Write tests for edge cases and error handling
- Use Playwright for E2E testing
- Focus on testing value over coverage metrics
- Use descriptive test names that document behavior

**Rationale:** Testing ensures code correctness and prevents regressions, but tests should provide value rather than chase arbitrary coverage numbers.

---

### 2. Quality Gates

**MUST:**
- All commits MUST pass `pnpm type-check` with 0 errors
- All commits MUST pass `pnpm check` (Ultracite/Biome lint)
- Run `pnpm fix` before committing to auto-format
- No debug code in production (console.log, debugger)
- No unused imports or variables

**SHOULD:**
- Run quality checks locally before pushing
- Fix lint warnings immediately, don't accumulate debt
- Keep build times reasonable

**Quality Commands:**
```bash
pnpm type-check    # TypeScript strict mode check
pnpm check         # Ultracite/Biome lint check
pnpm fix           # Auto-fix linting and formatting
pnpm test:e2e      # Playwright E2E tests
```

**Rationale:** Quality gates catch issues early and maintain codebase health over time.

---

### 3. Code Architecture

**MUST:**
- Follow existing code structure and organization patterns
- Use shadcn/ui components - add with `pnpm dlx shadcn@latest add <component>`
- Never use native dialogs (`alert()`, `confirm()`) - use shadcn AlertDialog or Sonner toasts
- Use API routes, not server actions
- Use type-safe client from `@/lib/api-client` for backend calls
- Use Jotai atoms for state management (`lib/workflow-store.ts`)
- Use Drizzle ORM for database operations
- No barrel files (don't create index files that re-export)
- Remove unused code entirely - don't prefix with underscore

**SHOULD:**
- Keep modules focused and single-purpose
- Avoid circular dependencies
- Prefer composition over inheritance
- Keep functions small and focused
- Write self-documenting code
- Use meaningful names (no abbreviations)

**Rationale:** Consistent architecture makes code predictable and maintainable.

---

### 4. Plugin System

**MUST:**
- Each integration is a self-contained plugin in `plugins/`
- Run `pnpm discover-plugins` after adding/modifying plugins
- Plugin steps use `fetch` directly, not SDK client libraries
- All steps return standardized format:
  ```typescript
  // Success
  return { success: true, data: { id: "...", name: "..." } };
  // Error
  return { success: false, error: { message: "..." } };
  ```

**SHOULD:**
- Use `pnpm create-plugin` for new plugins
- Keep `stepHandler` focused on core logic
- Document credential requirements clearly

**Plugin Structure:**
```
plugins/my-integration/
  credentials.ts     # Credential type definition
  icon.tsx           # SVG icon component (or use Lucide)
  index.ts           # Plugin definition with registerIntegration()
  test.ts            # Connection test function
  steps/
    action.ts        # Step function with stepHandler
```

**Rationale:** The plugin system enables modular, testable integrations.

---

### 5. Type Safety

**MUST:**
- Use strict TypeScript mode
- No `any` type except in documented exceptional cases
- Validate external input at system boundaries
- Export type definitions for public APIs

**SHOULD:**
- Use Zod for runtime validation
- Prefer type inference over explicit annotations
- Use discriminated unions for state machines
- Use React 19 patterns (ref as prop, no forwardRef)

**Rationale:** Type safety prevents runtime errors and improves developer experience.

---

### 6. Version Control

**MUST:**
- Write clear, descriptive commit messages
- Keep commits focused and atomic
- Never commit broken code
- Never commit secrets or credentials
- Always use pnpm (never npm or yarn)

**SHOULD:**
- Keep PR/MR size manageable
- Update documentation with code changes
- Use branch naming: `feature/description`, `fix/description`

**Branch Naming Convention:**
- `feature/add-dark-mode` - New features
- `fix/login-bug` - Bug fixes
- `refactor/cleanup-auth` - Refactoring
- `docs/update-readme` - Documentation

**Rationale:** Good version control practices enable collaboration and debugging.

---

### 7. Error Handling

**MUST:**
- Handle all error cases explicitly
- Provide descriptive error messages
- Validate input at system boundaries
- Never swallow errors silently

**SHOULD:**
- Include context in error messages
- Use Sonner toasts for user-facing errors
- Log errors with appropriate levels

**Rationale:** Proper error handling improves debugging and user experience.

---

### 8. Documentation

**MUST:**
- Keep CLAUDE.md updated with project conventions
- Document public APIs and interfaces
- Document breaking changes in commits
- No emojis in code or documentation
- No file structure diagrams in documentation

**SHOULD:**
- Document non-obvious design decisions
- Keep inline comments minimal but meaningful

**Rationale:** Documentation reduces onboarding time and prevents knowledge loss.

---

### 9. Security

**MUST:**
- Never commit secrets or credentials
- Validate and sanitize user input
- Use parameterized queries (Drizzle handles this)
- Follow principle of least privilege

**SHOULD:**
- Keep dependencies updated
- Use environment variables for configuration

**Rationale:** Security is non-negotiable and must be built in from the start.

---

## Technology Stack

### Language and Runtime
- **TypeScript** - Primary language with strict mode
- **Node.js** - Runtime environment
- **React 19** - UI framework
- **Next.js 16** - Full-stack framework

### Key Libraries
- **@xyflow/react** - Visual workflow editor (React Flow)
- **Jotai** - State management
- **Drizzle ORM** - Database ORM with PostgreSQL
- **shadcn/ui** - UI component library
- **Zod** - Runtime validation
- **better-auth** - Authentication
- **AI SDK** - AI integrations

### Quality Tools
- **Ultracite/Biome** - Linting and formatting
- **TypeScript** - Type checking
- **Playwright** - E2E testing

### Build Tools
- **pnpm** - Package manager (required)
- **tsx** - Script execution

---

## File Organization

Key directories:
- `app/` - Next.js app router pages and API routes
- `components/` - React components
- `lib/` - Shared utilities, stores, database schema
- `plugins/` - Integration plugins (self-contained)
- `scripts/` - Build and utility scripts
- `relentless/` - Relentless workspace and features

---

## Agent-Specific Guidelines

### For All AI Agents

**MUST:**
- Read spec.md and plan.md BEFORE starting work
- Read only the relevant story section from tasks.md
- Work on ONE story per iteration
- Run ALL quality checks before committing
- Update PRD after completing a story
- Append learnings to progress.txt

**SHOULD:**
- Review existing code patterns before modifying
- Ask questions when requirements are unclear
- Document non-obvious decisions
- Keep commits small and focused

### Iteration Workflow

1. Read spec.md, plan.md, checklist.md
2. Find your story in tasks.md (only read that section)
3. Review relevant existing code
4. Write tests for critical paths
5. Implement the feature
6. Run `pnpm type-check` and `pnpm fix`
7. Run `pnpm test:e2e` if applicable
8. Commit with clear, descriptive message
9. Update PRD: `passes: true`
10. Append to progress.txt
11. Check if all stories complete

---

## Governance

### Amendment Process

1. Propose changes via PR
2. Discuss with team
3. Update version semantically:
   - **MAJOR**: Breaking changes to principles
   - **MINOR**: New principles added
   - **PATCH**: Clarifications, typo fixes
4. Update `Last Amended` date
5. Document rationale for change

### Compliance

- Constitution is checked before each feature implementation
- Violations should be flagged in code review
- Repeated violations require team discussion
- Emergency exceptions require documentation

### Review Schedule

- **Quarterly**: Full constitution review
- **Per Feature**: Relevance check
- **On Issues**: Investigate if constitution gap

---

**Constitution Version:** 1.0.0
**Compatible with:** Relentless v0.2.0+
