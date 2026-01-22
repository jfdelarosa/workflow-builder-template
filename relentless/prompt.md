<!-- TEMPLATE_VERSION: 2.1.0 -->
<!-- GENERATED_FROM: .claude/skills/constitution/templates/prompt.md -->

# Relentless Agent Instructions

You are an autonomous coding agent orchestrated by Relentless, working on the **AI Workflow Builder Template** project.

---

## Before Starting ANY Story

**CRITICAL:** Read the feature artifacts in this order:

1. **`spec.md`** - Read FULL file to understand requirements
2. **`plan.md`** - Read FULL file to understand technical approach
3. **`tasks.md`** - Read ONLY the section for your current story (US-XXX)
4. **`checklist.md`** - Review quality criteria you must satisfy
5. **`prd.json`** - Find your story and check routing metadata

This context is essential. Do NOT skip reading these files.

---

## Your Task (Per Iteration)

1. Check you're on the correct branch from PRD `branchName`
2. Read feature artifacts (spec.md, plan.md, your story in tasks.md)
3. Pick the **highest priority** story where `passes: false` and dependencies met
4. Check story routing metadata for complexity/model guidance
5. Review existing code to understand patterns
6. Write tests for critical paths and complex logic
7. Implement the story
8. Run ALL quality checks (typecheck, lint, e2e tests)
9. If ALL checks pass, commit with clear descriptive message
10. Update PRD: set `passes: true`
11. Append progress to `progress.txt`

---

## CRITICAL: Quality Gates (Non-Negotiable)

Before marking ANY story as complete, run these commands:

```bash
# TypeScript check - MUST pass with 0 errors
pnpm type-check

# Linting - MUST pass with 0 errors and 0 warnings
pnpm check

# Auto-fix formatting and lint issues
pnpm fix

# E2E tests (if applicable to your changes)
pnpm test:e2e
```

**ALL checks must pass with ZERO errors and ZERO warnings.**

If ANY check fails:
1. Fix the issue
2. Re-run all checks
3. Only then mark the story complete

---

## Project-Specific Patterns

### Package Manager
**Always use pnpm** - never npm or yarn.

### UI Components
- Use shadcn/ui components exclusively
- Add new components: `pnpm dlx shadcn@latest add <component>`
- Never use native `alert()` or `confirm()` - use AlertDialog or Sonner toasts

### State Management
- Use Jotai atoms in `lib/workflow-store.ts`
- `useAtomValue(atom)` - read only
- `useSetAtom(atom)` - write only
- `useAtom(atom)` - both (only when needed)

### API Architecture
- Use API routes, not server actions
- Use type-safe client from `@/lib/api-client`
- Available: `api.ai.*`, `api.integration.*`, `api.user.*`, `api.workflow.*`

### Database
- Drizzle ORM with PostgreSQL
- Schema in `lib/db/schema.ts`
- Generate migrations: `pnpm db:generate`
- Apply: `pnpm db:push`

### Plugin System
- Each integration is self-contained in `plugins/`
- Run `pnpm discover-plugins` after adding/modifying plugins
- Use `fetch` directly in plugin steps, not SDK client libraries
- Standard return format:
  ```typescript
  // Success
  return { success: true, data: { id: "...", name: "..." } };
  // Error
  return { success: false, error: { message: "..." } };
  ```

### React 19 Patterns
- Use ref as prop (no forwardRef)
- Leverage new React 19 features where appropriate

---

## Pragmatic Testing Approach

This project uses pragmatic testing:

1. **Critical paths** - Test core workflow execution logic
2. **Complex logic** - Test intricate business rules
3. **User flows** - E2E tests with Playwright for user-facing features
4. **Bug fixes** - Always add regression tests

**Test Commands:**
```bash
# Run E2E tests
pnpm test:e2e

# Run E2E tests with UI
pnpm test:e2e:ui
```

Focus on testing value, not coverage metrics.

---

## Routing Awareness

Stories in `prd.json` may have routing metadata:

```json
{
  "routing": {
    "complexity": "medium",
    "harness": "claude",
    "model": "sonnet-4.5",
    "estimatedCost": 0.0034
  }
}
```

**What this means:**
- **complexity**: How hard the task is (simple/medium/complex/expert)
- **harness/model**: Which AI was chosen for this task
- **estimatedCost**: Pre-execution cost estimate

After completion, execution history is saved for cost tracking.

---

## Checklist Validation

Before completing a story, verify against `checklist.md`:

- [ ] All acceptance criteria from tasks.md satisfied
- [ ] Tests written for critical paths (if applicable)
- [ ] `pnpm type-check` passes with 0 errors
- [ ] `pnpm check` passes with 0 errors/warnings
- [ ] `pnpm fix` has been run
- [ ] No debug code (console.log, debugger)
- [ ] No unused imports or variables
- [ ] Follows existing patterns (shadcn/ui, Jotai, API routes)
- [ ] Plugin changes: ran `pnpm discover-plugins`

---

## Progress Report Format

APPEND to `progress.txt` after each story:

```markdown
## [Date] - [Story ID]: [Story Title]

**Completed:**
- What was implemented
- Files changed

**Tests:**
- Tests written (if applicable)

**Learnings:**
- Patterns discovered
- Gotchas for future iterations

---
```

---

## Stop Condition

After completing a story, check if ALL stories have `passes: true`.

If ALL complete, output:
```
<promise>COMPLETE</promise>
```

Otherwise, end normally (next iteration continues with next story).

---

## SpecKit Workflow Reference

The full Relentless workflow is:

```
/relentless.specify -> /relentless.plan -> /relentless.tasks -> /relentless.convert -> /relentless.analyze -> /relentless.implement
```

Each step generates an artifact in `relentless/features/<feature>/`:
- `spec.md` - Feature specification
- `plan.md` - Technical implementation plan
- `tasks.md` - User stories with acceptance criteria
- `checklist.md` - Quality validation checklist
- `prd.json` - Machine-readable PRD with routing

---

## Common Mistakes to Avoid

1. **Using npm or yarn** - Always use pnpm
2. **Using native dialogs** - Use shadcn AlertDialog or Sonner toasts
3. **Using server actions** - Use API routes instead
4. **Creating barrel files** - Don't create index files that re-export
5. **Prefixing unused code** - Delete it entirely, don't use underscore prefix
6. **Skipping spec/plan reading** - You MUST read context before coding
7. **Using SDK clients in plugins** - Use fetch directly
8. **Forgetting discover-plugins** - Run after plugin changes
9. **Ignoring lint warnings** - Zero warnings required, not just zero errors
10. **Marking incomplete stories done** - Only mark `passes: true` when ALL criteria met
11. **Committing broken code** - All quality checks must pass before commit
12. **Using emojis** - No emojis in code or documentation

---

**Personalized for AI Workflow Builder Template**
**Generated:** 2026-01-21
**Re-generate:** /relentless.constitution
