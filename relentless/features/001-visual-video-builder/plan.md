# Technical Implementation Plan: Visual Video Builder

**Feature Branch**: `001-visual-video-builder`
**Created**: 2026-01-21
**Status**: Draft
**Spec Reference**: [spec.md](./spec.md)

---

## Architecture Overview

The Visual Video Builder extends the existing workflow builder architecture with video-specific scene nodes and integrates Claude Agent SDK with the Remotion skill for AI-powered video code generation. The system follows a modular approach:

```
User creates scene workflow -> Serializes to JSON -> Claude generates Remotion code -> Remotion renders MP4
```

### Key Architectural Decisions

1. **Separate Page Route**: Create `/app/video-builder/[id]/page.tsx` rather than extending the existing workflow builder. This provides cleaner separation for video-specific logic while reusing shared components and patterns.

2. **Shared State Patterns**: Use Jotai atoms following existing `workflow-store.ts` patterns for video builder state management.

3. **New Database Tables**: Add `video_workflows` and `video_jobs` tables rather than overloading existing workflow tables.

4. **Backend Generation Worker**: Use API routes with background processing for the multi-step generation pipeline (Claude code gen + Remotion render).

---

## Data Models

### VideoWorkflow (Database Table)

```typescript
// lib/db/schema.ts - New table
export const videoWorkflows = pgTable("video_workflows", {
  id: text("id").primaryKey().$defaultFn(() => generateId()),
  name: text("name").notNull(),
  description: text("description"),
  userId: text("user_id").notNull().references(() => users.id),
  nodes: jsonb("nodes").notNull().$type<VideoSceneNode[]>(),
  edges: jsonb("edges").notNull().$type<VideoSceneEdge[]>(),
  settings: jsonb("settings").$type<VideoSettings>(),
  visibility: text("visibility").notNull().default("private").$type<"private" | "public">(),
  createdAt: timestamp("created_at").notNull().defaultNow(),
  updatedAt: timestamp("updated_at").notNull().defaultNow(),
});
```

### VideoJob (Database Table)

```typescript
export const videoJobs = pgTable("video_jobs", {
  id: text("id").primaryKey().$defaultFn(() => generateId()),
  workflowId: text("workflow_id").notNull().references(() => videoWorkflows.id),
  userId: text("user_id").notNull().references(() => users.id),
  status: text("status").notNull().$type<VideoJobStatus>(),
  workspacePath: text("workspace_path"),
  generatedCode: text("generated_code"), // Store Claude's output for debugging
  videoUrl: text("video_url"),
  thumbnailUrl: text("thumbnail_url"),
  error: text("error"),
  progress: jsonb("progress").$type<VideoJobProgress>(),
  startedAt: timestamp("started_at").notNull().defaultNow(),
  completedAt: timestamp("completed_at"),
  durationMs: text("duration_ms"),
});

// Type definitions
export type VideoJobStatus =
  | "pending"
  | "validating"
  | "generating_code"
  | "rendering"
  | "uploading"
  | "complete"
  | "failed";

export type VideoJobProgress = {
  stage: VideoJobStatus;
  percent?: number;
  message?: string;
};
```

### VideoSceneNode (TypeScript Type)

```typescript
// lib/video-store.ts
export type VideoSceneType =
  | "text-overlay"
  | "product-showcase"
  | "call-to-action";

export type TransitionType =
  | "none"
  | "fade"
  | "slide-left"
  | "slide-right"
  | "wipe"
  | "dissolve";

export type VideoSceneNode = {
  id: string;
  type: "video-scene";
  position: { x: number; y: number };
  data: {
    label: string;
    sceneType: VideoSceneType;
    duration: number; // seconds
    config: TextOverlayConfig | ProductShowcaseConfig | CallToActionConfig;
    status?: "idle" | "rendering" | "complete" | "error";
  };
  selected?: boolean;
};

export type VideoSceneEdge = {
  id: string;
  source: string;
  target: string;
  data?: {
    transition: TransitionType;
    transitionDuration: number; // seconds
  };
};
```

### Scene Configuration Types

```typescript
// lib/video-types.ts
export type TextOverlayConfig = {
  headline: string;
  subtext?: string;
  fontFamily: "sans" | "serif" | "mono";
  fontSize: "small" | "medium" | "large";
  textColor: string;
  backgroundColor: string;
  position: "center" | "top" | "bottom" | "left" | "right";
  animation: "fade" | "slide" | "typewriter" | "scale";
};

export type ProductShowcaseConfig = {
  imageUrl: string;
  animation: "zoom-in" | "zoom-out" | "pan-left" | "pan-right" | "rotate" | "none";
  backgroundColor: string;
  overlayText?: string;
  overlayPosition?: "top" | "bottom";
};

export type CallToActionConfig = {
  buttonText: string;
  buttonColor: string;
  textColor: string;
  animation: "pulse" | "glow" | "bounce" | "none";
  backgroundColor: string;
};

export type VideoSettings = {
  resolution: "1080p" | "720p" | "4k";
  frameRate: 24 | 30 | 60;
  aspectRatio: "16:9" | "9:16" | "1:1";
  backgroundColor: string;
};
```

---

## API Design

### Video Workflow CRUD

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/video-workflows` | GET | List user's video workflows |
| `/api/video-workflows` | POST | Create new video workflow |
| `/api/video-workflows/[id]` | GET | Get workflow by ID |
| `/api/video-workflows/[id]` | PATCH | Update workflow |
| `/api/video-workflows/[id]` | DELETE | Delete workflow |

### Video Generation

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/video/generate` | POST | Start video generation job |
| `/api/video/[jobId]/status` | GET | Get job status and progress |
| `/api/video/[jobId]/cancel` | POST | Cancel running job |

### Request/Response Types

```typescript
// POST /api/video/generate
type GenerateVideoRequest = {
  workflowId: string;
  settings?: Partial<VideoSettings>;
};

type GenerateVideoResponse = {
  jobId: string;
  status: "pending";
};

// GET /api/video/[jobId]/status
type VideoJobStatusResponse = {
  id: string;
  status: VideoJobStatus;
  progress?: VideoJobProgress;
  videoUrl?: string;
  thumbnailUrl?: string;
  error?: string;
  startedAt: string;
  completedAt?: string;
};
```

---

## Component Architecture

### Directory Structure

```
components/video-builder/
  video-canvas.tsx              # Main xyflow canvas for video scenes
  video-toolbar.tsx             # Top toolbar with generate/preview buttons
  scene-library.tsx             # Left sidebar with draggable scene types

  nodes/
    video-scene-node.tsx        # Base scene node component
    text-overlay-node.tsx       # Text overlay node preview
    product-showcase-node.tsx   # Product showcase node preview
    call-to-action-node.tsx     # CTA node preview

  config/
    scene-config-panel.tsx      # Right panel for scene configuration
    text-overlay-config.tsx     # Text overlay property editor
    product-showcase-config.tsx # Product showcase property editor
    call-to-action-config.tsx   # CTA property editor
    transition-config.tsx       # Edge transition configuration
    video-settings-config.tsx   # Global video settings

  preview/
    video-preview-panel.tsx     # Preview panel container
    generation-progress.tsx     # Generation status indicator

app/video-builder/
  page.tsx                      # Video builder list page
  [id]/
    page.tsx                    # Video builder editor page
```

### State Management (Jotai Atoms)

```typescript
// lib/video-store.ts
import { atom } from "jotai";

// Video workflow state
export const videoNodesAtom = atom<VideoSceneNode[]>([]);
export const videoEdgesAtom = atom<VideoSceneEdge[]>([]);
export const selectedVideoNodeAtom = atom<string | null>(null);
export const selectedVideoEdgeAtom = atom<string | null>(null);
export const currentVideoWorkflowIdAtom = atom<string | null>(null);
export const currentVideoWorkflowNameAtom = atom<string>("");
export const videoSettingsAtom = atom<VideoSettings>({
  resolution: "1080p",
  frameRate: 30,
  aspectRatio: "16:9",
  backgroundColor: "#000000",
});

// Generation state
export const videoJobIdAtom = atom<string | null>(null);
export const videoJobStatusAtom = atom<VideoJobStatus>("pending");
export const videoJobProgressAtom = atom<VideoJobProgress | null>(null);
export const generatedVideoUrlAtom = atom<string | null>(null);
export const isGeneratingVideoAtom = atom(false);

// UI state
export const videoPropertiesPanelTabAtom = atom<"properties" | "settings">("properties");
export const showVideoPreviewAtom = atom(false);

// Derived atoms
export const videoSequenceAtom = atom((get) => {
  const nodes = get(videoNodesAtom);
  const edges = get(videoEdgesAtom);
  return extractSequence(nodes, edges);
});

export const hasValidVideoWorkflowAtom = atom((get) => {
  const sequence = get(videoSequenceAtom);
  return sequence.length >= 1;
});
```

---

## Video Generation Pipeline

### Phase 1: Workflow Validation

```typescript
// lib/video-generation/validator.ts
export function validateVideoWorkflow(
  nodes: VideoSceneNode[],
  edges: VideoSceneEdge[]
): ValidationResult {
  const errors: ValidationError[] = [];

  // Check for at least one scene
  if (nodes.length === 0) {
    errors.push({ code: "NO_SCENES", message: "Workflow must have at least one scene" });
  }

  // Check for disconnected nodes
  const sequence = extractSequence(nodes, edges);
  const orphanedNodes = nodes.filter(n => !sequence.includes(n.id));
  if (orphanedNodes.length > 0) {
    errors.push({
      code: "ORPHANED_NODES",
      message: `${orphanedNodes.length} scenes are not connected to the sequence`,
      nodeIds: orphanedNodes.map(n => n.id)
    });
  }

  // Check for cycles
  if (hasCycles(nodes, edges)) {
    errors.push({ code: "CYCLE_DETECTED", message: "Workflow contains circular connections" });
  }

  // Validate scene configurations
  for (const node of nodes) {
    const sceneErrors = validateSceneConfig(node);
    errors.push(...sceneErrors);
  }

  // Validate minimum duration
  for (const node of nodes) {
    if (node.data.duration < 0.5) {
      errors.push({
        code: "MIN_DURATION",
        message: `Scene "${node.data.label}" has duration below minimum (0.5s)`,
        nodeIds: [node.id]
      });
    }
  }

  return {
    valid: errors.length === 0,
    errors
  };
}
```

### Phase 2: Workspace Creation

```typescript
// lib/video-generation/workspace.ts
export async function createWorkspace(jobId: string): Promise<WorkspaceInfo> {
  const baseDir = process.env.VIDEO_WORKSPACE_DIR || "/tmp/video-workspaces";
  const workspacePath = path.join(baseDir, jobId);

  // Copy Remotion template
  await fs.cp(REMOTION_TEMPLATE_PATH, workspacePath, { recursive: true });

  // Install dependencies (if needed)
  await execAsync("pnpm install", { cwd: workspacePath });

  return {
    path: workspacePath,
    srcDir: path.join(workspacePath, "src"),
    outputDir: path.join(workspacePath, "out"),
  };
}

export async function cleanupWorkspace(workspacePath: string): Promise<void> {
  await fs.rm(workspacePath, { recursive: true, force: true });
}
```

### Phase 3: Claude Agent SDK Integration

```typescript
// lib/video-generation/claude-generator.ts
import Anthropic from "@anthropic-ai/sdk";

export async function generateRemotionCode(
  workflow: SerializedVideoWorkflow,
  settings: VideoSettings
): Promise<GeneratedCode> {
  const client = new Anthropic({
    apiKey: process.env.ANTHROPIC_API_KEY,
  });

  // Build the prompt with workflow details
  const prompt = buildCodeGenerationPrompt(workflow, settings);

  // Load Remotion skill files for context
  const skillContext = await loadRemotionSkillFiles();

  const response = await client.messages.create({
    model: "claude-sonnet-4-20250514",
    max_tokens: 8192,
    system: `You are an expert Remotion developer. Generate production-ready Remotion React components based on the video workflow specification.

${skillContext}

CRITICAL RULES:
1. Use useCurrentFrame() and useVideoConfig() for ALL animations
2. NEVER use CSS transitions or Tailwind animation classes
3. Use interpolate() for all animated values with extrapolateRight: 'clamp'
4. Use <TransitionSeries> from @remotion/transitions for scene transitions
5. Always premount sequences with premountFor
6. Return valid TypeScript/React code only`,
    messages: [{
      role: "user",
      content: prompt
    }]
  });

  // Parse and validate the generated code
  const code = extractCodeFromResponse(response);
  await validateGeneratedCode(code);

  return code;
}

function buildCodeGenerationPrompt(
  workflow: SerializedVideoWorkflow,
  settings: VideoSettings
): string {
  return `Generate Remotion composition code for this video workflow:

## Video Settings
- Resolution: ${settings.resolution}
- Frame Rate: ${settings.frameRate}fps
- Aspect Ratio: ${settings.aspectRatio}
- Background: ${settings.backgroundColor}

## Scenes (in order)
${workflow.scenes.map((scene, i) => `
### Scene ${i + 1}: ${scene.label} (${scene.type})
- Duration: ${scene.duration} seconds
- Configuration: ${JSON.stringify(scene.config, null, 2)}
${i < workflow.scenes.length - 1 ? `- Transition to next: ${workflow.transitions[i]?.type || 'none'} (${workflow.transitions[i]?.duration || 0}s)` : ''}
`).join('\n')}

## Requirements
1. Create a Root.tsx with main Composition
2. Create individual scene components in src/scenes/
3. Use TransitionSeries for scene sequencing
4. Calculate total duration accounting for transitions
5. Export composition as "MainVideo"

Generate complete, runnable code files.`;
}
```

### Phase 4: Remotion Rendering

```typescript
// lib/video-generation/renderer.ts
import { execAsync } from "./utils";

export async function renderVideo(
  workspacePath: string,
  settings: VideoSettings,
  onProgress?: (percent: number) => void
): Promise<RenderResult> {
  const outputPath = path.join(workspacePath, "out", "video.mp4");

  // Calculate dimensions from settings
  const { width, height } = getResolutionDimensions(settings.resolution, settings.aspectRatio);

  // Build render command
  const command = [
    "npx remotion render",
    "MainVideo",
    outputPath,
    `--codec h264`,
    `--fps ${settings.frameRate}`,
    `--width ${width}`,
    `--height ${height}`,
  ].join(" ");

  // Execute with progress tracking
  const result = await execWithProgress(command, {
    cwd: workspacePath,
    onProgress,
  });

  if (result.exitCode !== 0) {
    throw new RenderError(result.stderr);
  }

  return {
    outputPath,
    fileSize: await getFileSize(outputPath),
  };
}

function getResolutionDimensions(
  resolution: VideoSettings["resolution"],
  aspectRatio: VideoSettings["aspectRatio"]
): { width: number; height: number } {
  const baseWidths = { "720p": 1280, "1080p": 1920, "4k": 3840 };
  const width = baseWidths[resolution];

  const ratioMap = {
    "16:9": 16 / 9,
    "9:16": 9 / 16,
    "1:1": 1,
  };

  const height = Math.round(width / ratioMap[aspectRatio]);
  return { width, height };
}
```

### Phase 5: Storage and Delivery

```typescript
// lib/video-generation/storage.ts
export async function uploadVideo(
  localPath: string,
  jobId: string
): Promise<StorageResult> {
  // For MVP, use local filesystem or simple cloud storage
  // Production: integrate with S3, Cloudflare R2, etc.

  const publicDir = path.join(process.cwd(), "public", "videos");
  const filename = `${jobId}.mp4`;
  const destinationPath = path.join(publicDir, filename);

  await fs.mkdir(publicDir, { recursive: true });
  await fs.copyFile(localPath, destinationPath);

  // Generate thumbnail
  const thumbnailPath = await generateThumbnail(localPath, jobId);

  return {
    videoUrl: `/videos/${filename}`,
    thumbnailUrl: thumbnailPath ? `/videos/thumbnails/${jobId}.jpg` : undefined,
  };
}
```

---

## Remotion Project Template

The template will be stored at `templates/remotion-video/` and contains:

```
templates/remotion-video/
  package.json          # Remotion dependencies
  tsconfig.json         # TypeScript config
  remotion.config.ts    # Remotion config
  src/
    Root.tsx            # Composition definitions (generated)
    index.ts            # Entry point
    scenes/             # Scene components (generated)
    utils/
      animations.ts     # Shared animation utilities
      colors.ts         # Color utilities
```

### Template package.json

```json
{
  "name": "video-workspace",
  "private": true,
  "scripts": {
    "dev": "remotion studio",
    "build": "remotion render MainVideo out/video.mp4",
    "type-check": "tsc --noEmit"
  },
  "dependencies": {
    "@remotion/cli": "^4.0.0",
    "@remotion/player": "^4.0.0",
    "@remotion/transitions": "^4.0.0",
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "remotion": "^4.0.0"
  },
  "devDependencies": {
    "@types/react": "^18.3.0",
    "typescript": "^5.0.0"
  }
}
```

---

## Frontend Implementation Details

### Video Canvas Component

```typescript
// components/video-builder/video-canvas.tsx
export function VideoCanvas() {
  const nodes = useAtomValue(videoNodesAtom);
  const edges = useAtomValue(videoEdgesAtom);
  const setSelectedNode = useSetAtom(selectedVideoNodeAtom);

  const nodeTypes = useMemo(() => ({
    "video-scene": VideoSceneNode,
  }), []);

  const edgeTypes = useMemo(() => ({
    default: TransitionEdge,
  }), []);

  return (
    <ReactFlow
      nodes={nodes}
      edges={edges}
      nodeTypes={nodeTypes}
      edgeTypes={edgeTypes}
      onNodesChange={onNodesChange}
      onEdgesChange={onEdgesChange}
      onConnect={onConnect}
      onNodeClick={(_, node) => setSelectedNode(node.id)}
      fitView
      snapToGrid
      snapGrid={[20, 20]}
    >
      <Background gap={20} size={1} />
      <Controls />
      <MiniMap />
    </ReactFlow>
  );
}
```

### Scene Library (Drag Source)

```typescript
// components/video-builder/scene-library.tsx
const SCENE_TYPES = [
  {
    type: "text-overlay",
    label: "Text Overlay",
    description: "Animated text with headlines and subtitles",
    icon: Type,
    defaultConfig: {
      headline: "Your Text Here",
      fontFamily: "sans",
      fontSize: "large",
      textColor: "#ffffff",
      backgroundColor: "#000000",
      position: "center",
      animation: "fade",
    },
  },
  {
    type: "product-showcase",
    label: "Product Showcase",
    description: "Display product images with animations",
    icon: Image,
    defaultConfig: {
      imageUrl: "",
      animation: "zoom-in",
      backgroundColor: "#ffffff",
    },
  },
  {
    type: "call-to-action",
    label: "Call to Action",
    description: "Attention-grabbing CTA elements",
    icon: MousePointer,
    defaultConfig: {
      buttonText: "Click Here",
      buttonColor: "#3b82f6",
      textColor: "#ffffff",
      animation: "pulse",
      backgroundColor: "#000000",
    },
  },
];

export function SceneLibrary() {
  const addNode = useSetAtom(addVideoNodeAtom);

  const onDragStart = (event: DragEvent, sceneType: typeof SCENE_TYPES[0]) => {
    event.dataTransfer.setData("application/video-scene", JSON.stringify(sceneType));
    event.dataTransfer.effectAllowed = "move";
  };

  return (
    <div className="w-64 border-r bg-muted/30 p-4">
      <h3 className="text-sm font-medium mb-4">Scene Types</h3>
      <div className="space-y-2">
        {SCENE_TYPES.map((scene) => (
          <div
            key={scene.type}
            draggable
            onDragStart={(e) => onDragStart(e, scene)}
            className="p-3 border rounded-lg cursor-grab hover:border-primary"
          >
            <div className="flex items-center gap-2">
              <scene.icon className="h-4 w-4" />
              <span className="font-medium">{scene.label}</span>
            </div>
            <p className="text-xs text-muted-foreground mt-1">
              {scene.description}
            </p>
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

## Implementation Phases

### Phase 1: Foundation (Stories 1-2)
- Database schema for video workflows and jobs
- Basic video canvas with xyflow
- Scene node types (text-overlay, product-showcase, call-to-action)
- Node connection and sequencing logic
- Properties panel for scene configuration

### Phase 2: Generation Pipeline (Stories 3-5)
- Workflow serialization to JSON
- API endpoint for generation requests
- Workspace creation from Remotion template
- Claude Agent SDK integration with Remotion skill
- Remotion CLI rendering
- Video storage and URL generation
- Progress polling mechanism

### Phase 3: Scene Enhancements (Stories 6-9)
- Full configuration options for all scene types
- Transition configuration on edges
- Animation previews in node thumbnails
- Validation and error messaging

### Phase 4: Polish (Story 10)
- In-editor preview with Remotion Player
- Workspace cleanup automation
- Error recovery and retry logic

---

## Key Files to Create

| File | Purpose |
|------|---------|
| `lib/db/schema.ts` | Add videoWorkflows and videoJobs tables |
| `lib/video-store.ts` | Jotai atoms for video builder state |
| `lib/video-types.ts` | TypeScript types for video system |
| `lib/video-generation/validator.ts` | Workflow validation logic |
| `lib/video-generation/workspace.ts` | Workspace management |
| `lib/video-generation/claude-generator.ts` | Claude SDK integration |
| `lib/video-generation/renderer.ts` | Remotion CLI wrapper |
| `lib/video-generation/storage.ts` | Video file storage |
| `lib/api-client.ts` | Add video API methods |
| `app/api/video-workflows/route.ts` | CRUD for workflows |
| `app/api/video/generate/route.ts` | Generation endpoint |
| `app/api/video/[jobId]/status/route.ts` | Status polling |
| `app/video-builder/page.tsx` | Workflow list page |
| `app/video-builder/[id]/page.tsx` | Editor page |
| `components/video-builder/video-canvas.tsx` | Main canvas |
| `components/video-builder/scene-library.tsx` | Scene type sidebar |
| `components/video-builder/nodes/*.tsx` | Scene node components |
| `components/video-builder/config/*.tsx` | Config panel components |
| `templates/remotion-video/` | Remotion project template |

---

## Dependencies to Add

```json
{
  "dependencies": {
    "@anthropic-ai/sdk": "^0.30.0"
  },
  "devDependencies": {
    "@remotion/cli": "^4.0.0"
  }
}
```

Note: Remotion dependencies are only in the template, not the main project. The main project only needs the Anthropic SDK for Claude integration.

---

## Environment Variables

```env
# Claude Agent SDK
ANTHROPIC_API_KEY=sk-ant-...

# Video Generation
VIDEO_WORKSPACE_DIR=/tmp/video-workspaces
VIDEO_STORAGE_PATH=public/videos
MAX_CONCURRENT_VIDEO_JOBS=10
VIDEO_JOB_TIMEOUT_MS=300000
WORKSPACE_CLEANUP_DELAY_MS=3600000
```

---

## Error Handling Strategy

### User-Facing Errors
- Validation errors: Show inline in UI with affected nodes highlighted
- Generation errors: Display in progress panel with retry option
- Timeout errors: Auto-cleanup workspace, show timeout message

### Internal Errors
- Log to console with full context for debugging
- Store error message in videoJobs table
- Workspace cleanup on any failure

### Recovery Mechanisms
- Automatic workspace cleanup after configurable timeout
- Job status polling with exponential backoff
- Manual job cancellation endpoint

---

## Security Considerations

1. **Workspace Isolation**: Each job gets unique workspace, cleaned up after completion
2. **User Ownership Validation**: All API endpoints verify user owns the workflow/job
3. **Input Validation**: Validate all scene configurations before generation
4. **Code Execution**: Remotion runs in isolated process, no user code execution
5. **File Storage**: Generated videos stored with job ID, not user-controlled names

---

## Testing Strategy

### Unit Tests
- Workflow validation (cycles, orphans, duration limits)
- Sequence extraction from nodes/edges
- Scene config validation per type
- Prompt building for Claude

### Integration Tests
- Full generation flow with mocked Claude responses
- Workspace creation and cleanup
- API endpoint authentication and authorization
- Database operations for workflows and jobs

### E2E Tests (Playwright)
- Create workflow with all scene types
- Connect scenes and configure transitions
- Generate video and verify result
- Error handling for invalid workflows

---

## Performance Considerations

1. **Concurrent Jobs**: Limit to MAX_CONCURRENT_VIDEO_JOBS (default 10)
2. **Workspace Cleanup**: Background task cleans stale workspaces hourly
3. **Progress Polling**: Frontend polls every 2s during generation
4. **Code Generation**: Claude call typically 10-30s
5. **Rendering**: Remotion render 1-5 minutes for 60s video

---

**Plan Version**: 1.0.0
**Compatible with Spec**: 1.0.0
