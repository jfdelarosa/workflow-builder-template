# Quality Validation Checklist: Visual Video Builder

**Feature Branch**: `001-visual-video-builder`
**Created**: 2026-01-21
**Status**: Draft
**Spec Reference**: [spec.md](./spec.md)
**Plan Reference**: [plan.md](./plan.md)
**Tasks Reference**: [tasks.md](./tasks.md)

---

## How to Use This Checklist

- [ ] Unchecked items are pending validation
- [x] Checked items have been verified
- Items marked **(BLOCKER)** must pass before feature completion
- Items marked **(CRITICAL)** should pass but have workarounds
- Items marked **(NICE-TO-HAVE)** are optional enhancements

---

## 1. Database and Data Layer

### Schema Validation
- [ ] **(BLOCKER)** `video_workflows` table created with all required fields
- [ ] **(BLOCKER)** `video_jobs` table created with all required fields
- [ ] **(BLOCKER)** Foreign key relationships properly defined (workflowId -> videoWorkflows, userId -> users)
- [ ] **(BLOCKER)** Migrations generated via `pnpm db:generate` (no manual SQL)
- [ ] **(BLOCKER)** Migrations applied successfully via `pnpm db:push`
- [ ] **(CRITICAL)** TypeScript types exported and match database schema
- [ ] **(CRITICAL)** JSONB columns have proper TypeScript types (nodes, edges, settings, progress)

### Data Integrity
- [ ] **(BLOCKER)** Cascade delete configured for jobs when workflow deleted
- [ ] **(CRITICAL)** User ownership enforced on all queries
- [ ] **(CRITICAL)** Default values set correctly (status, visibility, timestamps)

---

## 2. Type Safety

### Core Types
- [ ] **(BLOCKER)** `VideoSceneType` union includes: text-overlay, product-showcase, call-to-action
- [ ] **(BLOCKER)** `TransitionType` union includes: none, fade, slide-left, slide-right, wipe, dissolve
- [ ] **(BLOCKER)** `VideoSceneNode` extends xyflow Node structure with video-specific data
- [ ] **(BLOCKER)** `VideoSceneEdge` extends xyflow Edge structure with transition data
- [ ] **(BLOCKER)** `VideoJobStatus` type includes all states: pending, validating, generating_code, rendering, uploading, complete, failed

### Configuration Types
- [ ] **(CRITICAL)** `TextOverlayConfig` has all required fields (headline, fontFamily, fontSize, textColor, backgroundColor, position, animation)
- [ ] **(CRITICAL)** `ProductShowcaseConfig` has all required fields (imageUrl, animation, backgroundColor)
- [ ] **(CRITICAL)** `CallToActionConfig` has all required fields (buttonText, buttonColor, textColor, animation, backgroundColor)
- [ ] **(CRITICAL)** `VideoSettings` has all required fields (resolution, frameRate, aspectRatio, backgroundColor)

### Compilation
- [ ] **(BLOCKER)** `pnpm type-check` passes with 0 errors
- [ ] **(CRITICAL)** No `any` types except documented exceptions

---

## 3. State Management

### Jotai Atoms
- [ ] **(BLOCKER)** `videoNodesAtom` correctly manages VideoSceneNode array
- [ ] **(BLOCKER)** `videoEdgesAtom` correctly manages VideoSceneEdge array
- [ ] **(BLOCKER)** `selectedVideoNodeAtom` tracks selected node ID
- [ ] **(BLOCKER)** `selectedVideoEdgeAtom` tracks selected edge ID
- [ ] **(CRITICAL)** `videoSettingsAtom` has sensible defaults (1080p, 30fps, 16:9)
- [ ] **(CRITICAL)** `videoSequenceAtom` derives correct sequence order from topology
- [ ] **(CRITICAL)** `hasValidVideoWorkflowAtom` returns true only for valid workflows

### State Updates
- [ ] **(CRITICAL)** Node additions update state correctly
- [ ] **(CRITICAL)** Node deletions update state correctly
- [ ] **(CRITICAL)** Edge additions/deletions update state correctly
- [ ] **(CRITICAL)** Configuration changes propagate to node data
- [ ] **(NICE-TO-HAVE)** Undo/redo support (out of scope for v1)

---

## 4. Canvas and UI

### Video Canvas (React Flow)
- [ ] **(BLOCKER)** Canvas renders without errors
- [ ] **(BLOCKER)** Pan and zoom work correctly
- [ ] **(BLOCKER)** Grid background displays
- [ ] **(CRITICAL)** Controls and minimap display
- [ ] **(CRITICAL)** Empty state shows helpful instructions
- [ ] **(CRITICAL)** Canvas responsive to container size

### Scene Library Sidebar
- [ ] **(BLOCKER)** All three scene types displayed (Text Overlay, Product Showcase, Call to Action)
- [ ] **(BLOCKER)** Each scene type shows icon, label, and description
- [ ] **(CRITICAL)** Draggable items have appropriate cursor and hover states
- [ ] **(CRITICAL)** Icons from Lucide render correctly

### Drag and Drop
- [ ] **(BLOCKER)** Drag preview shows during drag
- [ ] **(BLOCKER)** Drop on canvas creates node at correct position
- [ ] **(BLOCKER)** New node has default configuration for scene type
- [ ] **(CRITICAL)** Node displays scene type icon and label
- [ ] **(CRITICAL)** Multiple nodes can be added

### Scene Nodes
- [ ] **(BLOCKER)** Text Overlay node displays text preview
- [ ] **(BLOCKER)** Product Showcase node displays image or placeholder
- [ ] **(BLOCKER)** Call to Action node displays button preview
- [ ] **(CRITICAL)** All nodes show duration badge
- [ ] **(CRITICAL)** Nodes have input/output handles for connections
- [ ] **(CRITICAL)** Node selection is visually indicated

### Properties Panel
- [ ] **(BLOCKER)** Panel opens when node selected
- [ ] **(BLOCKER)** Panel shows correct fields for each scene type
- [ ] **(BLOCKER)** Duration field accepts numeric input with min 0.5s
- [ ] **(CRITICAL)** Changes update node data in real-time
- [ ] **(CRITICAL)** Panel uses shadcn/ui form components
- [ ] **(CRITICAL)** Color pickers work correctly

### Scene Connections
- [ ] **(BLOCKER)** Edges can be created by dragging between handles
- [ ] **(BLOCKER)** Edges are visually styled
- [ ] **(CRITICAL)** Invalid connections prevented (multiple inputs to same node)
- [ ] **(CRITICAL)** Edge deletion works
- [ ] **(NICE-TO-HAVE)** Visual feedback for valid drop targets

### Toolbar
- [ ] **(BLOCKER)** Save button saves workflow state
- [ ] **(BLOCKER)** Generate Video button triggers generation
- [ ] **(CRITICAL)** Generate button disabled when workflow invalid
- [ ] **(CRITICAL)** Workflow name is editable
- [ ] **(NICE-TO-HAVE)** Auto-save indicator shows status

---

## 5. Workflow Validation

### Validation Rules
- [ ] **(BLOCKER)** Empty workflow (no nodes) detected
- [ ] **(BLOCKER)** Orphaned nodes (not in sequence) detected
- [ ] **(BLOCKER)** Circular connections detected and rejected
- [ ] **(BLOCKER)** Minimum duration (0.5s) enforced
- [ ] **(CRITICAL)** Required fields validated per scene type
- [ ] **(CRITICAL)** Invalid image URLs detected (Product Showcase)

### Validation UI
- [ ] **(CRITICAL)** Validation errors displayed clearly
- [ ] **(CRITICAL)** Affected nodes highlighted on validation errors
- [ ] **(CRITICAL)** Valid workflow shows ready state

---

## 6. API Endpoints

### Video Workflow CRUD
- [ ] **(BLOCKER)** POST /api/video-workflows creates workflow
- [ ] **(BLOCKER)** GET /api/video-workflows lists user's workflows
- [ ] **(BLOCKER)** GET /api/video-workflows/[id] returns workflow
- [ ] **(BLOCKER)** PATCH /api/video-workflows/[id] updates workflow
- [ ] **(BLOCKER)** DELETE /api/video-workflows/[id] deletes workflow
- [ ] **(BLOCKER)** User ownership enforced on all endpoints
- [ ] **(CRITICAL)** api-client.ts has typed methods for all endpoints

### Video Generation
- [ ] **(BLOCKER)** POST /api/video/generate returns jobId
- [ ] **(BLOCKER)** GET /api/video/[jobId]/status returns job state
- [ ] **(CRITICAL)** Job status includes progress percentage and message
- [ ] **(CRITICAL)** Completed jobs include videoUrl and thumbnailUrl
- [ ] **(CRITICAL)** Failed jobs include error message

### Authentication
- [ ] **(BLOCKER)** All endpoints require authentication
- [ ] **(BLOCKER)** Unauthorized requests return 401

---

## 7. Video Generation Pipeline

### Workspace Management
- [ ] **(BLOCKER)** Unique workspace created per job
- [ ] **(BLOCKER)** Remotion template cloned correctly
- [ ] **(BLOCKER)** Workspace path stored in job record
- [ ] **(CRITICAL)** Concurrent workspaces isolated
- [ ] **(CRITICAL)** Workspace cleanup on success
- [ ] **(CRITICAL)** Workspace cleanup on failure

### Claude Integration
- [ ] **(BLOCKER)** Remotion skill files loaded for context
- [ ] **(BLOCKER)** Prompt includes workflow scenes, settings, transitions
- [ ] **(BLOCKER)** Claude generates Remotion React components
- [ ] **(CRITICAL)** Generated code passes TypeScript check
- [ ] **(CRITICAL)** Errors from Claude captured and reported

### Remotion Rendering
- [ ] **(BLOCKER)** Remotion CLI executes with correct settings
- [ ] **(BLOCKER)** MP4 file produced at expected path
- [ ] **(CRITICAL)** Resolution matches video settings
- [ ] **(CRITICAL)** Frame rate matches video settings
- [ ] **(CRITICAL)** Render errors captured and reported
- [ ] **(NICE-TO-HAVE)** Progress tracked during render

### Storage
- [ ] **(BLOCKER)** Rendered MP4 copied to public storage
- [ ] **(BLOCKER)** Video URL is publicly accessible
- [ ] **(CRITICAL)** Thumbnail generated from video
- [ ] **(CRITICAL)** URLs stored in job record

---

## 8. User Experience

### Progress Feedback
- [ ] **(BLOCKER)** Generation status displayed during process
- [ ] **(CRITICAL)** Progress percentage shown
- [ ] **(CRITICAL)** Stage-specific messages shown (validating, generating code, rendering, uploading)
- [ ] **(CRITICAL)** Video player shown on completion
- [ ] **(CRITICAL)** Error message shown on failure

### Error Handling
- [ ] **(BLOCKER)** User-friendly error messages displayed
- [ ] **(CRITICAL)** Validation errors show which nodes are affected
- [ ] **(CRITICAL)** Generation errors provide actionable feedback
- [ ] **(NICE-TO-HAVE)** Retry button on failure

---

## 9. Scene Type Configuration

### Text Overlay (Story 6)
- [ ] **(CRITICAL)** Headline and subtext configurable
- [ ] **(CRITICAL)** Font family selectable (sans, serif, mono)
- [ ] **(CRITICAL)** Font size selectable (small, medium, large)
- [ ] **(CRITICAL)** Text color configurable with color picker
- [ ] **(CRITICAL)** Background color configurable
- [ ] **(CRITICAL)** Position selectable (center, top, bottom, left, right)
- [ ] **(CRITICAL)** Animation selectable (fade, slide, typewriter, scale)
- [ ] **(CRITICAL)** Node preview reflects configured colors and text

### Product Showcase (Story 7)
- [ ] **(CRITICAL)** Image URL input with validation
- [ ] **(CRITICAL)** Image preview in config panel
- [ ] **(CRITICAL)** Animation selectable (zoom-in, zoom-out, pan-left, pan-right, rotate, none)
- [ ] **(CRITICAL)** Background color configurable
- [ ] **(CRITICAL)** Optional overlay text and position
- [ ] **(CRITICAL)** Node shows image thumbnail
- [ ] **(CRITICAL)** Image loading errors handled gracefully

### Call to Action (Story 8)
- [ ] **(CRITICAL)** Button text configurable
- [ ] **(CRITICAL)** Button color configurable
- [ ] **(CRITICAL)** Text color configurable
- [ ] **(CRITICAL)** Animation selectable (pulse, glow, bounce, none)
- [ ] **(CRITICAL)** Background color configurable
- [ ] **(CRITICAL)** Node shows button styling preview

### Scene Transitions (Story 9)
- [ ] **(CRITICAL)** Edge click opens transition config
- [ ] **(CRITICAL)** Transition type selectable (none, fade, slide-left, slide-right, wipe, dissolve)
- [ ] **(CRITICAL)** Transition duration configurable (0.5s - 3s)
- [ ] **(CRITICAL)** Edge style indicates transition type
- [ ] **(CRITICAL)** Default is no transition (cut)

### Video Settings (Story 25)
- [ ] **(CRITICAL)** Resolution selectable (720p, 1080p, 4k)
- [ ] **(CRITICAL)** Frame rate selectable (24, 30, 60)
- [ ] **(CRITICAL)** Aspect ratio selectable (16:9, 9:16, 1:1)
- [ ] **(CRITICAL)** Background color configurable
- [ ] **(CRITICAL)** Settings persist with workflow

---

## 10. Quality Gates

### Linting and Formatting
- [ ] **(BLOCKER)** `pnpm check` passes with 0 errors
- [ ] **(BLOCKER)** `pnpm fix` applied to all new files
- [ ] **(BLOCKER)** No unused imports or variables
- [ ] **(BLOCKER)** No console.log or debugger statements in production code

### Component Standards
- [ ] **(BLOCKER)** All dialogs use shadcn AlertDialog or Sonner toasts (no native dialogs)
- [ ] **(CRITICAL)** shadcn/ui components used for forms
- [ ] **(CRITICAL)** React 19 patterns used (ref as prop, no forwardRef)
- [ ] **(CRITICAL)** No barrel files created

### Code Organization
- [ ] **(CRITICAL)** Files organized per plan.md directory structure
- [ ] **(CRITICAL)** No circular dependencies
- [ ] **(CRITICAL)** Unused code removed entirely (not prefixed with underscore)
- [ ] **(CRITICAL)** No emojis in code or documentation

---

## 11. Testing

### Unit Tests
- [ ] **(CRITICAL)** Workflow serialization tested
- [ ] **(CRITICAL)** Workflow validation tested (cycles, orphans, duration)
- [ ] **(CRITICAL)** Scene configuration validation tested
- [ ] **(CRITICAL)** Sequence extraction tested

### Integration Tests
- [ ] **(CRITICAL)** Full generation flow tested with mocked Claude
- [ ] **(CRITICAL)** Workspace lifecycle tested
- [ ] **(CRITICAL)** API endpoints tested with authentication
- [ ] **(NICE-TO-HAVE)** Concurrent job handling tested

### E2E Tests
- [ ] **(CRITICAL)** Create workflow with all scene types
- [ ] **(CRITICAL)** Connect scenes and configure transitions
- [ ] **(CRITICAL)** Generate video and verify result
- [ ] **(NICE-TO-HAVE)** Error handling for invalid workflows

---

## 12. Edge Cases

### Input Validation
- [ ] **(CRITICAL)** Invalid image URL handled (Product Showcase)
- [ ] **(CRITICAL)** Very long text content handled (truncation or error)
- [ ] **(CRITICAL)** Zero-duration scene rejected
- [ ] **(CRITICAL)** Unsupported file types rejected

### System Errors
- [ ] **(CRITICAL)** Claude generation failure handled gracefully
- [ ] **(CRITICAL)** Remotion render failure handled gracefully
- [ ] **(CRITICAL)** Timeout during generation handled
- [ ] **(NICE-TO-HAVE)** Disk space exhaustion handled

### User Disconnection
- [ ] **(CRITICAL)** Job continues if user disconnects
- [ ] **(CRITICAL)** User can retrieve result on reconnect via job ID

---

## 13. Security

### Input Sanitization
- [ ] **(BLOCKER)** User input validated at API boundaries
- [ ] **(BLOCKER)** No command injection vulnerabilities
- [ ] **(CRITICAL)** Image URLs validated before use

### Authorization
- [ ] **(BLOCKER)** User can only access their own workflows
- [ ] **(BLOCKER)** User can only access their own jobs
- [ ] **(CRITICAL)** No privilege escalation possible

### File Safety
- [ ] **(BLOCKER)** Generated videos stored with job ID, not user-controlled names
- [ ] **(BLOCKER)** Workspaces isolated per job
- [ ] **(CRITICAL)** No secrets in generated code

---

## 14. Performance

### Editor Performance
- [ ] **(CRITICAL)** Editor loads and is interactive within 3 seconds (NFR-004)
- [ ] **(CRITICAL)** No jank when dragging nodes
- [ ] **(CRITICAL)** No jank when adding edges

### Generation Performance
- [ ] **(CRITICAL)** Generation completes within 5 minutes for 60-second video (NFR-001)
- [ ] **(CRITICAL)** System handles 10 concurrent jobs without failure (NFR-002)
- [ ] **(NICE-TO-HAVE)** Progress updates every 2 seconds

---

## 15. Documentation

### Developer Documentation
- [ ] **(CRITICAL)** API endpoints documented in code
- [ ] **(CRITICAL)** Type definitions documented
- [ ] **(CRITICAL)** Environment variables documented

### User Documentation
- [ ] **(NICE-TO-HAVE)** Empty state provides guidance
- [ ] **(NICE-TO-HAVE)** Tooltips explain scene types

---

## 16. Success Criteria Validation

### SC-001: Usability
- [ ] **(BLOCKER)** User can create 3-scene workflow in under 5 minutes

### SC-002: Reliability
- [ ] **(CRITICAL)** 90% of generation requests complete successfully

### SC-003: Accuracy
- [ ] **(CRITICAL)** Generated videos match workflow intent (scene order, content, timing)

### SC-004: Scalability
- [ ] **(CRITICAL)** 10 concurrent generation requests handled without failure

### SC-005: Iteration
- [ ] **(CRITICAL)** User can modify and regenerate at least 5 times

### SC-006: Cleanup
- [ ] **(CRITICAL)** No orphaned workspace directories after 24 hours

---

## Checklist Summary

| Category | Blocker | Critical | Nice-to-Have |
|----------|---------|----------|--------------|
| Database | 7 | 4 | 0 |
| Type Safety | 10 | 6 | 0 |
| State Management | 6 | 7 | 1 |
| Canvas and UI | 25 | 20 | 2 |
| Validation | 5 | 4 | 0 |
| API Endpoints | 10 | 4 | 0 |
| Generation Pipeline | 11 | 9 | 1 |
| User Experience | 2 | 6 | 1 |
| Scene Configuration | 0 | 28 | 0 |
| Quality Gates | 6 | 7 | 0 |
| Testing | 0 | 9 | 2 |
| Edge Cases | 0 | 9 | 2 |
| Security | 5 | 3 | 0 |
| Performance | 0 | 5 | 1 |
| Documentation | 0 | 3 | 2 |
| Success Criteria | 1 | 5 | 0 |
| **TOTAL** | **88** | **129** | **12** |

---

## Reviewer Sign-off

| Reviewer | Date | Status |
|----------|------|--------|
| | | |

---

**Checklist Version**: 1.0.0
**Compatible with Spec**: 1.0.0
**Compatible with Plan**: 1.0.0
**Compatible with Tasks**: 1.0.0
