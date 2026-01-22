# Project Constitution

**Version:** 1.0.0
**Ratified:** 2026-01-21
**Last Amended:** 2026-01-21

---

## Overview

This document defines the governing principles, patterns, and constraints for the **Product Video Generator** project. All AI agents and developers MUST follow these guidelines when working on the codebase.

**Project Summary:** A visual video builder that transforms workflow-builder-template into a product video generator using xyflow for scene composition, Claude Agent SDK for code generation, and Remotion for video rendering.

---

## Core Principles

### 1. Test-Driven Development (TDD)

**MUST:**
- Write tests BEFORE implementation code
- Verify tests FAIL before writing implementation
- All new features MUST have test coverage
- All bug fixes MUST include regression tests
- Tests MUST be part of acceptance criteria
- Test Claude Agent SDK integrations with mocked responses
- Test scene-to-prompt conversions with snapshot tests

**SHOULD:**
- Aim for >80% code coverage on critical paths
- Write integration tests for API endpoints (`/api/generate-video`, `/api/projects`)
- Write E2E tests for the video builder flow using Playwright
- Use descriptive test names that document behavior
- Test Remotion compositions with `@remotion/testing`

**Rationale:** TDD ensures code correctness, documents behavior, and prevents regressions. Tests written first force clear thinking about requirements.

---

### 2. Quality Gates

**MUST:**
- All commits MUST pass `pnpm type-check` with 0 errors
- All commits MUST pass `pnpm check` (Biome) with 0 errors AND 0 warnings
- All commits MUST pass `pnpm test`
- No debug code in production (console.log, debugger)
- No unused imports or variables
- No hardcoded API keys or secrets

**SHOULD:**
- Run `pnpm check && pnpm type-check && pnpm test` locally before pushing
- Fix lint warnings immediately, don't accumulate debt
- Keep build times under 60 seconds
- Run `pnpm knip` to detect unused exports

**Rationale:** Quality gates catch issues early and maintain codebase health over time.

---

### 3. Code Architecture

**MUST:**
- Follow existing workflow-builder-template structure and patterns
- Keep scene nodes, editors, and Remotion compositions in separate modules
- Avoid circular dependencies between UI, API, and video generation layers
- Export types alongside implementations
- Keep Claude Agent SDK logic isolated in `lib/claude-agent/`
- Keep Remotion-specific code in `remotion/` workspace

**SHOULD:**
- Prefer composition over inheritance
- Keep functions small and focused (<50 lines)
- Write self-documenting code
- Use meaningful names (no abbreviations)
- Separate concerns: UI components don't call Claude SDK directly

**Rationale:** Consistent architecture makes code predictable and maintainable.

---

### 4. Type Safety

**MUST:**
- Use strict TypeScript mode
- No `any` type except in documented exceptional cases
- Validate external input at API boundaries with Zod
- Export type definitions for all scene types
- Type all Claude Agent SDK responses
- Type all workflow configurations

**SHOULD:**
- Use Zod schemas that mirror TypeScript types
- Prefer type inference over explicit annotations
- Use discriminated unions for scene types
- Document complex type constraints

**Rationale:** Type safety prevents runtime errors and improves developer experience.

---

### 5. Version Control

**MUST:**
- Write clear, descriptive commit messages
- Reference user story IDs: `feat: [US-XXX] - Description`
- Keep commits focused and atomic
- Never commit broken code
- Never commit secrets, API keys, or credentials
- Never commit generated Remotion workspaces

**SHOULD:**
- Use conventional commit format
- Keep PR/MR size manageable (<500 lines)
- Update documentation with code changes
- Squash fixup commits before merge

**Rationale:** Good version control practices enable collaboration and debugging.

---

### 6. Error Handling

**MUST:**
- Handle all Claude Agent SDK errors explicitly
- Handle Remotion render failures gracefully
- Provide descriptive error messages to users
- Validate workflow JSON at API boundaries
- Never swallow errors silently
- Log errors with request context for debugging

**SHOULD:**
- Include scene ID and type in error messages
- Use typed error classes for different failure modes
- Provide recovery suggestions (retry, simplify workflow)
- Implement proper timeout handling for video generation

**Rationale:** Proper error handling improves debugging and user experience.

---

### 7. Documentation

**MUST:**
- Document all scene types and their props
- Document Claude Agent SDK integration patterns
- Document breaking changes in commits
- Keep README updated with setup instructions
- Document the prompt-building strategy

**SHOULD:**
- Document Remotion skill configuration
- Include example workflows
- Document troubleshooting steps for render failures
- Keep inline comments minimal but meaningful

**Rationale:** Documentation reduces onboarding time and prevents knowledge loss.

---

### 8. Security

**MUST:**
- Never commit secrets or credentials
- Store `ANTHROPIC_API_KEY` in environment variables only
- Validate and sanitize user input in workflows
- Sanitize file paths in Remotion workspaces
- Isolate each render in its own workspace
- Clean up temporary workspaces after render

**SHOULD:**
- Keep dependencies updated
- Run security audits periodically
- Implement rate limiting for `/api/generate-video`
- Validate uploaded media files (images, audio)

**Rationale:** Security is non-negotiable and must be built in from the start.

---

## Technology Stack

### Language & Runtime
- **TypeScript** - Primary language (strict mode)
- **Node.js 18+** - Runtime environment
- **React 19** - UI framework

### Core Framework
- **Next.js 15** - Full-stack framework with App Router
- **xyflow (React Flow)** - Visual workflow/scene canvas
- **Remotion 4.x** - Programmatic video rendering
- **Claude Agent SDK** - AI-powered code generation

### Database & Auth
- **PostgreSQL** - Primary database (Neon)
- **Drizzle ORM** - Type-safe database access
- **Better Auth** - Authentication

### UI & Styling
- **shadcn/ui** - Component library
- **Tailwind CSS** - Styling
- **Jotai** - State management

### AI & Skills
- **@anthropic-ai/claude-agent-sdk** - Agent orchestration
- **remotion-dev/skills** - Remotion best practices skill

### Quality Tools
- **Biome** - Linting and formatting
- **TypeScript** - Type checking
- **Vitest** - Unit testing
- **Playwright** - E2E testing

---

## File Organization

```
product-video-generator/
├── .claude/
│   └── skills/
│       └── remotion/              # Installed Remotion skill
│           ├── SKILL.md
│           └── rules/
├── app/
│   ├── api/
│   │   ├── projects/              # Project CRUD
│   │   │   └── route.ts
│   │   ├── generate-video/        # Claude Agent SDK endpoint
│   │   │   └── route.ts
│   │   └── render/                # Render status/management
│   │       └── route.ts
│   └── (main)/
│       └── project/
│           └── [id]/
│               └── page.tsx       # Video builder UI
├── components/
│   ├── nodes/                     # xyflow scene nodes
│   │   ├── product-showcase-node.tsx
│   │   ├── text-overlay-node.tsx
│   │   ├── transition-node.tsx
│   │   ├── cta-node.tsx
│   │   └── index.ts
│   ├── scene-editor/              # Property editors
│   │   ├── product-showcase-editor.tsx
│   │   ├── text-overlay-editor.tsx
│   │   └── index.ts
│   └── preview/
│       └── video-preview.tsx      # Remotion Player
├── lib/
│   ├── claude-agent/              # SDK integration (isolated)
│   │   ├── client.ts              # SDK wrapper
│   │   ├── prompts.ts             # Prompt builders
│   │   └── types.ts               # Response types
│   ├── video/
│   │   ├── scene-types.ts         # Scene type definitions
│   │   ├── workflow-to-prompt.ts  # Conversion logic
│   │   └── workspace.ts           # Workspace management
│   └── db/
│       └── schema.ts              # Database schema
├── remotion/                      # Remotion workspace template
│   ├── src/
│   │   ├── Root.tsx
│   │   └── compositions/
│   ├── package.json
│   └── remotion.config.ts
├── drizzle/                       # Migrations
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── relentless/                    # Relentless workspace
│   ├── config.json
│   ├── constitution.md
│   ├── prompt.md
│   └── features/
└── package.json
```

---

## Agent-Specific Guidelines

### For All AI Agents

**MUST:**
- Read spec.md and plan.md BEFORE starting work
- Read only the relevant story section from tasks.md
- Work on ONE story per iteration
- Follow TDD - write tests first
- Run ALL quality checks before committing
- Update PRD after completing a story
- Append learnings to progress.txt
- Use the Remotion skill when generating video code
- Never modify the installed `.claude/skills/remotion/` directory

**SHOULD:**
- Review existing code patterns before modifying
- Ask questions when requirements are unclear
- Document non-obvious decisions
- Keep commits small and focused
- Test prompt changes with sample workflows

### Iteration Workflow

1. Read spec.md, plan.md, checklist.md
2. Find your story in tasks.md (only read that section)
3. Review relevant existing code
4. Write tests FIRST (TDD)
5. Verify tests FAIL
6. Implement minimum code to pass tests
7. Run `pnpm check && pnpm type-check && pnpm test`
8. Commit with proper message format
9. Update PRD: `passes: true`
10. Append to progress.txt
11. Check if all stories complete

### Claude Agent SDK Usage

**MUST:**
- Always set `settingSources: ['project']` to load skills
- Always set explicit `allowedTools` array
- Always set `cwd` to an isolated workspace path
- Always handle streaming responses properly
- Always clean up workspaces after render completes

**SHOULD:**
- Use `permissionMode: 'acceptEdits'` for automated renders
- Log all agent messages for debugging
- Implement timeout handling for long renders
- Cache successful compositions when workflows are identical

---

## Routing and Cost Optimization

When using Relentless Auto Mode:

**MUST:**
- Respect routing decisions in prd.json
- Report actual costs vs estimated costs
- Not override routing without explicit permission

**SHOULD:**
- Use appropriate model for task complexity
- Consider cost when choosing approaches
- Track and report token usage
- Use `sonnet` model for Claude Agent SDK video generation
- Consider `haiku` for simple scene validations

**Modes:**
- `free` - Free tier models only (~95% savings)
- `cheap` - Budget models (~75% savings)
- `good` - Balanced quality/cost (~50% savings)
- `genius` - Premium models (no savings)

**Video Generation Considerations:**
- Each video generation request uses Claude Agent SDK tokens
- Complex workflows with many scenes cost more
- Consider caching generated compositions for identical workflows
- Batch similar scene types to optimize skill loading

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

## Project-Specific Constraints

### Scene System

**MUST:**
- All scene types MUST be defined in `lib/video/scene-types.ts`
- All scene nodes MUST have corresponding editor components
- Scene props MUST be validated with Zod schemas
- Scene durations MUST be specified in seconds

**SHOULD:**
- Keep scene components stateless when possible
- Use sensible defaults for optional scene props
- Provide preview thumbnails for scene types

### Claude Agent SDK Integration

**MUST:**
- SDK calls MUST be isolated to `lib/claude-agent/` module
- Prompts MUST be built from structured workflow data
- Workspaces MUST be isolated per render request
- Skills MUST be loaded via `settingSources: ['project']`

**SHOULD:**
- Log all SDK interactions for debugging
- Implement retry logic with exponential backoff
- Stream progress updates to the frontend
- Validate generated code before rendering

### Remotion Integration

**MUST:**
- Remotion template MUST live in `remotion/` directory
- Generated compositions MUST use Tailwind for styling
- All media assets MUST be validated before use
- Render output MUST be stored in blob storage

**SHOULD:**
- Use Remotion Player for preview
- Support multiple output formats (MP4, WebM)
- Support multiple resolutions (1080p, 720p, vertical)
- Implement render queue for concurrent requests

---

**Version:** 1.0.0
**Compatible with:** Relentless v0.2.0+