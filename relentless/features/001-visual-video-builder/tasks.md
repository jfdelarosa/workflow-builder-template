# User Stories and Tasks: Visual Video Builder

**Feature Branch**: `001-visual-video-builder`
**Created**: 2026-01-21
**Status**: Draft
**Spec Reference**: [spec.md](./spec.md)
**Plan Reference**: [plan.md](./plan.md)

---

## User Stories

### US-001: Database Schema Setup
**Priority**: P0 (Foundation)
**Depends On**: None

As a developer, I need the database schema for video workflows and jobs so that video data can be persisted.

**Acceptance Criteria**:
- [ ] `video_workflows` table exists with all fields from plan (id, name, description, userId, nodes, edges, settings, visibility, timestamps)
- [ ] `video_jobs` table exists with all fields (id, workflowId, userId, status, workspacePath, generatedCode, videoUrl, thumbnailUrl, error, progress, timestamps)
- [ ] Foreign key relationships properly defined
- [ ] Migrations generated and applied successfully
- [ ] TypeScript types exported for both tables

**Tasks**:
- [ ] Add `videoWorkflows` table definition to `lib/db/schema.ts`
- [ ] Add `videoJobs` table definition to `lib/db/schema.ts`
- [ ] Run `pnpm db:generate` to create migration
- [ ] Run `pnpm db:push` to apply migration
- [ ] Run `pnpm type-check` to verify types

---

### US-002: Video Type Definitions
**Priority**: P0 (Foundation)
**Depends On**: None

As a developer, I need TypeScript type definitions for the video builder so that the codebase has type safety.

**Acceptance Criteria**:
- [ ] `VideoSceneType` union type defined (text-overlay, product-showcase, call-to-action)
- [ ] `TransitionType` union type defined (none, fade, slide-left, slide-right, wipe, dissolve)
- [ ] `VideoSceneNode` type matches xyflow Node structure with video-specific data
- [ ] `VideoSceneEdge` type matches xyflow Edge structure with transition data
- [ ] Scene configuration types defined (TextOverlayConfig, ProductShowcaseConfig, CallToActionConfig)
- [ ] `VideoSettings` type defined (resolution, frameRate, aspectRatio, backgroundColor)
- [ ] `VideoJobStatus` and `VideoJobProgress` types defined

**Tasks**:
- [ ] Create `lib/video-types.ts` with all type definitions
- [ ] Run `pnpm type-check` to verify types compile

---

### US-003: Video Builder State Management
**Priority**: P0 (Foundation)
**Depends On**: US-002

As a developer, I need Jotai atoms for video builder state so that components can share and update state.

**Acceptance Criteria**:
- [ ] `videoNodesAtom` manages array of VideoSceneNode
- [ ] `videoEdgesAtom` manages array of VideoSceneEdge
- [ ] `selectedVideoNodeAtom` tracks currently selected node
- [ ] `selectedVideoEdgeAtom` tracks currently selected edge
- [ ] `currentVideoWorkflowIdAtom` and `currentVideoWorkflowNameAtom` manage workflow identity
- [ ] `videoSettingsAtom` manages video output settings with defaults
- [ ] `videoJobIdAtom`, `videoJobStatusAtom`, `videoJobProgressAtom` manage generation state
- [ ] `videoSequenceAtom` derived atom extracts ordered sequence from nodes/edges
- [ ] `hasValidVideoWorkflowAtom` derived atom indicates if workflow can be generated

**Tasks**:
- [ ] Create `lib/video-store.ts` with all atoms
- [ ] Implement `extractSequence()` helper function for topological sort
- [ ] Run `pnpm type-check` to verify types

---

### US-004: Basic Scene Canvas Setup
**Priority**: P1
**Depends On**: US-001, US-002, US-003
**Spec Reference**: User Story 1

As a user, I want to see an empty canvas when I open the video builder so that I can start creating my video.

**Acceptance Criteria**:
- [ ] Video builder page loads at `/video-builder/[id]`
- [ ] Canvas displays using React Flow with grid background
- [ ] Canvas supports pan and zoom
- [ ] Canvas has controls and minimap
- [ ] Empty state shows helpful instructions

**Tasks**:
- [ ] Create `app/video-builder/page.tsx` (list page)
- [ ] Create `app/video-builder/[id]/page.tsx` (editor page)
- [ ] Create `components/video-builder/video-canvas.tsx` with React Flow setup
- [ ] Style canvas with background grid, controls, minimap
- [ ] Add empty state messaging
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-005: Scene Library Sidebar
**Priority**: P1
**Depends On**: US-004
**Spec Reference**: User Story 1

As a user, I want to see a list of available scene types in a sidebar so that I know what building blocks are available.

**Acceptance Criteria**:
- [ ] Sidebar displays on the left side of the canvas
- [ ] Shows Text Overlay, Product Showcase, and Call to Action scene types
- [ ] Each scene type shows icon, label, and brief description
- [ ] Scene items are visually draggable (cursor, hover state)

**Tasks**:
- [ ] Create `components/video-builder/scene-library.tsx`
- [ ] Define SCENE_TYPES constant with metadata for each scene type
- [ ] Style draggable scene items with icons from Lucide
- [ ] Integrate sidebar into video builder layout
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-006: Drag and Drop Scene Nodes
**Priority**: P1
**Depends On**: US-005
**Spec Reference**: User Story 1

As a user, I want to drag scene types from the sidebar onto the canvas so that I can add scenes to my video.

**Acceptance Criteria**:
- [ ] Dragging a scene type from sidebar shows drag preview
- [ ] Dropping on canvas creates a new node at drop position
- [ ] New node has default configuration for its scene type
- [ ] Node displays scene type icon and label
- [ ] Multiple nodes can be added

**Tasks**:
- [ ] Implement drag start handler in scene-library.tsx
- [ ] Implement drop handler in video-canvas.tsx
- [ ] Create `components/video-builder/nodes/video-scene-node.tsx` base component
- [ ] Wire up node creation to video store atoms
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-007: Scene Node Visual Components
**Priority**: P1
**Depends On**: US-006
**Spec Reference**: User Story 1

As a user, I want each scene node to display a visual preview so that I can identify my scenes at a glance.

**Acceptance Criteria**:
- [ ] Text Overlay node shows text preview with configured colors
- [ ] Product Showcase node shows image thumbnail or placeholder
- [ ] Call to Action node shows button preview
- [ ] Nodes show duration badge
- [ ] Nodes have connection handles (input left, output right)

**Tasks**:
- [ ] Create `components/video-builder/nodes/text-overlay-node.tsx`
- [ ] Create `components/video-builder/nodes/product-showcase-node.tsx`
- [ ] Create `components/video-builder/nodes/call-to-action-node.tsx`
- [ ] Add handle styling for connections
- [ ] Add duration badge to all node types
- [ ] Register node types in video-canvas.tsx
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-008: Scene Properties Panel
**Priority**: P1
**Depends On**: US-007
**Spec Reference**: User Story 1

As a user, I want to click a scene and see its properties panel so that I can configure the scene.

**Acceptance Criteria**:
- [ ] Clicking a node selects it and opens properties panel
- [ ] Properties panel appears on the right side
- [ ] Panel shows scene type-specific configuration fields
- [ ] Duration field is always visible (numeric input, min 0.5s)
- [ ] Changes update the node data in real-time

**Tasks**:
- [ ] Create `components/video-builder/config/scene-config-panel.tsx` container
- [ ] Create `components/video-builder/config/text-overlay-config.tsx`
- [ ] Create `components/video-builder/config/product-showcase-config.tsx`
- [ ] Create `components/video-builder/config/call-to-action-config.tsx`
- [ ] Implement atom update logic for configuration changes
- [ ] Style panel with shadcn/ui form components
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-009: Scene Node Connection and Sequencing
**Priority**: P1
**Depends On**: US-007
**Spec Reference**: User Story 2

As a user, I want to connect scene nodes with edges so that I can define the order of my video.

**Acceptance Criteria**:
- [ ] Dragging from output handle to input handle creates edge
- [ ] Edges are visually styled as video sequence connections
- [ ] Connection validation prevents invalid connections (e.g., multiple inputs)
- [ ] Sequence order can be determined by following edges from root

**Tasks**:
- [ ] Configure React Flow connection rules in video-canvas.tsx
- [ ] Implement onConnect handler to create edges
- [ ] Style edges with custom edge type
- [ ] Implement `extractSequence()` function in video-store.ts
- [ ] Add visual feedback for valid/invalid drop targets
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-010: Workflow Validation
**Priority**: P1
**Depends On**: US-009
**Spec Reference**: User Story 2, Edge Cases

As a user, I want the system to validate my workflow so that I know if there are issues before generating.

**Acceptance Criteria**:
- [ ] Validation detects empty workflows (no nodes)
- [ ] Validation detects orphaned nodes not in sequence
- [ ] Validation detects circular connections
- [ ] Validation enforces minimum duration (0.5s)
- [ ] Validation errors shown with affected nodes highlighted
- [ ] Valid workflow shows ready-to-generate state

**Tasks**:
- [ ] Create `lib/video-generation/validator.ts`
- [ ] Implement `validateVideoWorkflow()` function
- [ ] Implement `hasCycles()` helper for cycle detection
- [ ] Implement `validateSceneConfig()` per scene type
- [ ] Add validation state to video-store.ts
- [ ] Display validation errors in UI (toast or panel)
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-011: Video Workflow CRUD API
**Priority**: P2
**Depends On**: US-001, US-003
**Spec Reference**: User Story 3

As a user, I want to save and load my video workflows so that I can continue working on them later.

**Acceptance Criteria**:
- [ ] POST /api/video-workflows creates new workflow
- [ ] GET /api/video-workflows lists user's workflows
- [ ] GET /api/video-workflows/[id] retrieves single workflow
- [ ] PATCH /api/video-workflows/[id] updates workflow
- [ ] DELETE /api/video-workflows/[id] deletes workflow
- [ ] User can only access their own workflows
- [ ] api-client.ts has typed methods for all endpoints

**Tasks**:
- [ ] Create `app/api/video-workflows/route.ts` (list, create)
- [ ] Create `app/api/video-workflows/[id]/route.ts` (get, update, delete)
- [ ] Add video workflow methods to `lib/api-client.ts`
- [ ] Implement user ownership validation
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-012: Video Builder Toolbar
**Priority**: P2
**Depends On**: US-010, US-011
**Spec Reference**: User Story 3

As a user, I want a toolbar with save and generate buttons so that I can control my workflow actions.

**Acceptance Criteria**:
- [ ] Toolbar displays at top of video builder
- [ ] Save button saves current workflow state
- [ ] Generate Video button is enabled when workflow is valid
- [ ] Generate Video button is disabled with tooltip when invalid
- [ ] Workflow name is editable in toolbar
- [ ] Auto-save indicator shows save status

**Tasks**:
- [ ] Create `components/video-builder/video-toolbar.tsx`
- [ ] Implement save workflow handler
- [ ] Implement generate button with validation check
- [ ] Add workflow name input field
- [ ] Add auto-save with debounce
- [ ] Integrate toolbar into video builder layout
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-013: Workflow Serialization
**Priority**: P2
**Depends On**: US-009, US-010
**Spec Reference**: User Story 3

As a developer, I need to serialize the workflow canvas to structured JSON for the generation API.

**Acceptance Criteria**:
- [ ] Serialization includes all nodes with configurations
- [ ] Serialization includes edges with transition settings
- [ ] Serialization includes global video settings
- [ ] Scenes are ordered by sequence (not canvas position)
- [ ] JSON structure matches what Claude prompt builder expects

**Tasks**:
- [ ] Create `lib/video-generation/serializer.ts`
- [ ] Implement `serializeVideoWorkflow()` function
- [ ] Define `SerializedVideoWorkflow` type
- [ ] Add unit tests for serialization
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-014: Remotion Project Template
**Priority**: P2
**Depends On**: None
**Spec Reference**: User Story 4

As a developer, I need a Remotion project template that can be cloned for each generation job.

**Acceptance Criteria**:
- [ ] Template has valid package.json with Remotion dependencies
- [ ] Template has tsconfig.json for TypeScript
- [ ] Template has remotion.config.ts
- [ ] Template has src/ folder structure ready for generated code
- [ ] Template includes utility files for animations and colors
- [ ] `pnpm install` succeeds in template directory

**Tasks**:
- [ ] Create `templates/remotion-video/` directory
- [ ] Create `templates/remotion-video/package.json`
- [ ] Create `templates/remotion-video/tsconfig.json`
- [ ] Create `templates/remotion-video/remotion.config.ts`
- [ ] Create `templates/remotion-video/src/index.ts`
- [ ] Create `templates/remotion-video/src/utils/animations.ts`
- [ ] Create `templates/remotion-video/src/utils/colors.ts`
- [ ] Test template with manual `pnpm install`
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-015: Workspace Management
**Priority**: P2
**Depends On**: US-014
**Spec Reference**: User Story 4

As a developer, I need workspace creation and cleanup functions for isolated video generation.

**Acceptance Criteria**:
- [ ] `createWorkspace()` creates unique directory per job
- [ ] Workspace contains cloned Remotion template
- [ ] `cleanupWorkspace()` removes directory and contents
- [ ] Workspace paths are stored in video_jobs table
- [ ] Concurrent workspaces don't interfere with each other

**Tasks**:
- [ ] Create `lib/video-generation/workspace.ts`
- [ ] Implement `createWorkspace()` function
- [ ] Implement `cleanupWorkspace()` function
- [ ] Add environment variable for workspace base directory
- [ ] Add error handling for disk space issues
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-016: Claude Code Generation Integration
**Priority**: P2
**Depends On**: US-013, US-015
**Spec Reference**: User Story 4

As a developer, I need Claude Agent SDK integration to generate Remotion code from workflow JSON.

**Acceptance Criteria**:
- [ ] System loads Remotion skill files for Claude context
- [ ] Prompt includes workflow scenes, settings, and transitions
- [ ] Claude generates valid Remotion React components
- [ ] Generated code passes TypeScript type checking
- [ ] Generated code is written to workspace src/ directory
- [ ] Errors are captured and reported

**Tasks**:
- [ ] Add `@anthropic-ai/sdk` dependency
- [ ] Create `lib/video-generation/claude-generator.ts`
- [ ] Implement `loadRemotionSkillFiles()` function
- [ ] Implement `buildCodeGenerationPrompt()` function
- [ ] Implement `generateRemotionCode()` function
- [ ] Implement `extractCodeFromResponse()` parser
- [ ] Implement `validateGeneratedCode()` function
- [ ] Add environment variable for ANTHROPIC_API_KEY
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-017: Remotion Video Rendering
**Priority**: P2
**Depends On**: US-016
**Spec Reference**: User Story 5

As a developer, I need to execute Remotion CLI to render the generated code into an MP4 file.

**Acceptance Criteria**:
- [ ] Remotion render command executes with correct settings
- [ ] Output resolution matches video settings
- [ ] Frame rate matches video settings
- [ ] Progress can be tracked during render
- [ ] MP4 file is produced at expected output path
- [ ] Render errors are captured and reported

**Tasks**:
- [ ] Create `lib/video-generation/renderer.ts`
- [ ] Implement `renderVideo()` function
- [ ] Implement `getResolutionDimensions()` helper
- [ ] Implement progress parsing from Remotion output
- [ ] Add timeout handling for long renders
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-018: Video Storage and Delivery
**Priority**: P2
**Depends On**: US-017
**Spec Reference**: User Story 5

As a developer, I need to store rendered videos and return accessible URLs.

**Acceptance Criteria**:
- [ ] Rendered MP4 is copied to public storage location
- [ ] Video URL is publicly accessible
- [ ] Thumbnail is generated from video
- [ ] URLs are stored in video_jobs table
- [ ] Old videos can be cleaned up

**Tasks**:
- [ ] Create `lib/video-generation/storage.ts`
- [ ] Implement `uploadVideo()` function
- [ ] Implement `generateThumbnail()` function (ffmpeg)
- [ ] Add storage path configuration
- [ ] Add video cleanup function for old files
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-019: Video Generation API Endpoint
**Priority**: P2
**Depends On**: US-016, US-017, US-018
**Spec Reference**: User Story 3, 4, 5

As a user, I want to click Generate Video and have the system create my video.

**Acceptance Criteria**:
- [ ] POST /api/video/generate accepts workflowId and returns jobId
- [ ] Job is created in database with pending status
- [ ] Background process executes generation pipeline
- [ ] Pipeline steps: validate -> create workspace -> generate code -> render -> store
- [ ] Job status updated at each step
- [ ] Errors captured and job marked as failed

**Tasks**:
- [ ] Create `app/api/video/generate/route.ts`
- [ ] Create `lib/video-generation/pipeline.ts` orchestration
- [ ] Implement async job processing (no blocking API response)
- [ ] Update job status at each pipeline phase
- [ ] Handle errors and cleanup on failure
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-020: Job Status Polling
**Priority**: P2
**Depends On**: US-019
**Spec Reference**: User Story 5

As a user, I want to see progress updates while my video is generating.

**Acceptance Criteria**:
- [ ] GET /api/video/[jobId]/status returns current job state
- [ ] Response includes status, progress percentage, and message
- [ ] Completed jobs include videoUrl and thumbnailUrl
- [ ] Failed jobs include error message
- [ ] Frontend polls every 2 seconds during generation

**Tasks**:
- [ ] Create `app/api/video/[jobId]/status/route.ts`
- [ ] Create `components/video-builder/preview/generation-progress.tsx`
- [ ] Implement polling logic with useEffect and interval
- [ ] Display progress bar and status message
- [ ] Show video player on completion
- [ ] Show error message on failure
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-021: Text Overlay Scene Configuration
**Priority**: P3
**Depends On**: US-008
**Spec Reference**: User Story 6

As a user, I want to configure Text Overlay scenes with all available options.

**Acceptance Criteria**:
- [ ] Can set headline and optional subtext
- [ ] Can select font family (sans, serif, mono)
- [ ] Can select font size (small, medium, large)
- [ ] Can set text color and background color with color pickers
- [ ] Can select position (center, top, bottom, left, right)
- [ ] Can select animation type (fade, slide, typewriter, scale)
- [ ] Node preview updates to reflect configuration

**Tasks**:
- [ ] Enhance text-overlay-config.tsx with all fields
- [ ] Add color picker component (or use shadcn)
- [ ] Add font family selector
- [ ] Update text-overlay-node.tsx preview to show colors and text
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-022: Product Showcase Scene Configuration
**Priority**: P3
**Depends On**: US-008
**Spec Reference**: User Story 7

As a user, I want to configure Product Showcase scenes to display my products.

**Acceptance Criteria**:
- [ ] Can enter image URL with validation
- [ ] Image preview shows in configuration panel
- [ ] Can select animation type (zoom-in, zoom-out, pan-left, pan-right, rotate, none)
- [ ] Can set background color
- [ ] Can set optional overlay text and position
- [ ] Node preview shows image thumbnail

**Tasks**:
- [ ] Enhance product-showcase-config.tsx with all fields
- [ ] Add image URL input with preview
- [ ] Add image URL validation
- [ ] Update product-showcase-node.tsx to show image thumbnail
- [ ] Handle image loading errors gracefully
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-023: Call to Action Scene Configuration
**Priority**: P3
**Depends On**: US-008
**Spec Reference**: User Story 8

As a user, I want to configure Call to Action scenes to create compelling CTAs.

**Acceptance Criteria**:
- [ ] Can set button text
- [ ] Can set button color and text color
- [ ] Can select animation style (pulse, glow, bounce, none)
- [ ] Can set background color
- [ ] Node preview shows button styling

**Tasks**:
- [ ] Enhance call-to-action-config.tsx with all fields
- [ ] Update call-to-action-node.tsx to preview button style
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-024: Edge Transition Configuration
**Priority**: P3
**Depends On**: US-009
**Spec Reference**: User Story 9

As a user, I want to configure transitions between scenes by clicking on edges.

**Acceptance Criteria**:
- [ ] Clicking an edge selects it and shows transition panel
- [ ] Can select transition type (none, fade, slide-left, slide-right, wipe, dissolve)
- [ ] Can set transition duration (0.5s - 3s)
- [ ] Edge style updates to indicate transition type
- [ ] Default is no transition (cut)

**Tasks**:
- [ ] Create `components/video-builder/config/transition-config.tsx`
- [ ] Create custom edge component with transition indicator
- [ ] Add edge selection to video store
- [ ] Show transition panel when edge selected
- [ ] Style edges differently based on transition type
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-025: Video Settings Configuration
**Priority**: P3
**Depends On**: US-012
**Spec Reference**: Non-Functional Requirements

As a user, I want to configure global video settings like resolution and frame rate.

**Acceptance Criteria**:
- [ ] Settings accessible from toolbar or panel
- [ ] Can select resolution (720p, 1080p, 4k)
- [ ] Can select frame rate (24, 30, 60 fps)
- [ ] Can select aspect ratio (16:9, 9:16, 1:1)
- [ ] Can set background color
- [ ] Settings persist with workflow

**Tasks**:
- [ ] Create `components/video-builder/config/video-settings-config.tsx`
- [ ] Add settings button/panel to toolbar
- [ ] Wire settings to videoSettingsAtom
- [ ] Include settings in workflow save/load
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-026: Video Builder List Page
**Priority**: P3
**Depends On**: US-011

As a user, I want to see a list of my video workflows so that I can manage them.

**Acceptance Criteria**:
- [ ] Page shows all user's video workflows
- [ ] Each workflow shows name, thumbnail, and last updated date
- [ ] Can create new workflow from list
- [ ] Can delete workflow from list
- [ ] Clicking workflow opens editor

**Tasks**:
- [ ] Implement `app/video-builder/page.tsx` list view
- [ ] Create workflow card component
- [ ] Add create new workflow button
- [ ] Add delete workflow action with confirmation
- [ ] Add navigation to editor
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-027: Video Preview in Editor
**Priority**: P4
**Depends On**: US-020
**Spec Reference**: User Story 10

As a user, I want to preview my video in the editor before full generation.

**Acceptance Criteria**:
- [ ] Preview button opens preview panel
- [ ] Preview uses Remotion Player component
- [ ] Preview reflects current workflow state
- [ ] Play/pause controls work
- [ ] Preview updates when workflow changes

**Tasks**:
- [ ] Create `components/video-builder/preview/video-preview-panel.tsx`
- [ ] Integrate @remotion/player package
- [ ] Generate preview composition on-demand
- [ ] Add play/pause/scrub controls
- [ ] Handle preview generation errors
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-028: Workspace Cleanup Automation
**Priority**: P4
**Depends On**: US-015, US-019

As a developer, I need automatic cleanup of old workspaces to prevent disk space issues.

**Acceptance Criteria**:
- [ ] Workspaces cleaned up after successful job completion
- [ ] Workspaces cleaned up after configurable timeout for failed jobs
- [ ] Background cleanup job runs periodically
- [ ] No orphaned workspaces remain after 24 hours

**Tasks**:
- [ ] Add cleanup call to pipeline completion
- [ ] Create scheduled cleanup function
- [ ] Add WORKSPACE_CLEANUP_DELAY_MS environment variable
- [ ] Log cleanup actions for debugging
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-029: Error Recovery and Retry
**Priority**: P4
**Depends On**: US-019, US-020

As a user, I want to retry video generation if it fails.

**Acceptance Criteria**:
- [ ] Failed jobs show retry button
- [ ] Retry creates new job with same workflow
- [ ] Previous failed job workspace is cleaned up
- [ ] Retry respects concurrent job limits

**Tasks**:
- [ ] Add retry button to generation-progress.tsx
- [ ] Create retry endpoint or reuse generate
- [ ] Clean up failed workspace before retry
- [ ] Add retry count to prevent infinite loops
- [ ] Run `pnpm type-check && pnpm fix`

---

### US-030: Job Cancellation
**Priority**: P4
**Depends On**: US-019, US-020

As a user, I want to cancel a video generation in progress.

**Acceptance Criteria**:
- [ ] Cancel button appears during generation
- [ ] POST /api/video/[jobId]/cancel stops the job
- [ ] Workspace is cleaned up on cancel
- [ ] Job status set to cancelled
- [ ] User can start new generation after cancel

**Tasks**:
- [ ] Create `app/api/video/[jobId]/cancel/route.ts`
- [ ] Add cancel button to generation-progress.tsx
- [ ] Implement process termination for render
- [ ] Clean up workspace on cancel
- [ ] Add "cancelled" to VideoJobStatus type
- [ ] Run `pnpm type-check && pnpm fix`

---

## Dependency Graph

```
US-001 (DB Schema) ─────────────────────────────────────────┐
US-002 (Types) ─────────────────────────────────────────────┤
                                                            │
US-003 (State) ← US-002 ────────────────────────────────────┤
                                                            │
US-004 (Canvas) ← US-001, US-002, US-003 ───────────────────┤
                                                            │
US-005 (Scene Library) ← US-004 ────────────────────────────┤
                                                            │
US-006 (Drag & Drop) ← US-005 ──────────────────────────────┤
                                                            │
US-007 (Node Visuals) ← US-006 ─────────────────────────────┤
                                                            │
US-008 (Properties Panel) ← US-007 ─────────────────────────┤
                                                            │
US-009 (Connections) ← US-007 ──────────────────────────────┤
                                                            │
US-010 (Validation) ← US-009 ───────────────────────────────┤
                                                            │
US-011 (CRUD API) ← US-001, US-003 ─────────────────────────┤
                                                            │
US-012 (Toolbar) ← US-010, US-011 ──────────────────────────┤
                                                            │
US-013 (Serialization) ← US-009, US-010 ────────────────────┤
                                                            │
US-014 (Remotion Template) ─────────────────────────────────┤
                                                            │
US-015 (Workspace) ← US-014 ────────────────────────────────┤
                                                            │
US-016 (Claude Gen) ← US-013, US-015 ───────────────────────┤
                                                            │
US-017 (Render) ← US-016 ───────────────────────────────────┤
                                                            │
US-018 (Storage) ← US-017 ──────────────────────────────────┤
                                                            │
US-019 (Generate API) ← US-016, US-017, US-018 ─────────────┤
                                                            │
US-020 (Status Poll) ← US-019 ──────────────────────────────┤
                                                            │
US-021 (Text Config) ← US-008 ──────────────────────────────┤
US-022 (Product Config) ← US-008 ───────────────────────────┤
US-023 (CTA Config) ← US-008 ───────────────────────────────┤
US-024 (Transitions) ← US-009 ──────────────────────────────┤
US-025 (Settings) ← US-012 ─────────────────────────────────┤
US-026 (List Page) ← US-011 ────────────────────────────────┤
                                                            │
US-027 (Preview) ← US-020 ──────────────────────────────────┤
US-028 (Cleanup) ← US-015, US-019 ──────────────────────────┤
US-029 (Retry) ← US-019, US-020 ────────────────────────────┤
US-030 (Cancel) ← US-019, US-020 ───────────────────────────┘
```

---

## Implementation Order

### Wave 1: Foundation (P0)
1. US-001: Database Schema Setup
2. US-002: Video Type Definitions
3. US-003: Video Builder State Management

### Wave 2: Canvas MVP (P1)
4. US-004: Basic Scene Canvas Setup
5. US-005: Scene Library Sidebar
6. US-006: Drag and Drop Scene Nodes
7. US-007: Scene Node Visual Components
8. US-008: Scene Properties Panel
9. US-009: Scene Node Connection and Sequencing
10. US-010: Workflow Validation

### Wave 3: Generation Pipeline (P2)
11. US-011: Video Workflow CRUD API
12. US-012: Video Builder Toolbar
13. US-013: Workflow Serialization
14. US-014: Remotion Project Template
15. US-015: Workspace Management
16. US-016: Claude Code Generation Integration
17. US-017: Remotion Video Rendering
18. US-018: Video Storage and Delivery
19. US-019: Video Generation API Endpoint
20. US-020: Job Status Polling

### Wave 4: Scene Enhancements (P3)
21. US-021: Text Overlay Scene Configuration
22. US-022: Product Showcase Scene Configuration
23. US-023: Call to Action Scene Configuration
24. US-024: Edge Transition Configuration
25. US-025: Video Settings Configuration
26. US-026: Video Builder List Page

### Wave 5: Polish (P4)
27. US-027: Video Preview in Editor
28. US-028: Workspace Cleanup Automation
29. US-029: Error Recovery and Retry
30. US-030: Job Cancellation

---

**Tasks Version**: 1.0.0
**Compatible with Spec**: 1.0.0
**Compatible with Plan**: 1.0.0
