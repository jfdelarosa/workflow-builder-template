# Feature Specification: Visual Video Builder

**Feature Branch**: `001-visual-video-builder`
**Created**: 2026-01-21
**Status**: Draft
**Input**: User description: "Visual video builder with drag-and-drop scene nodes using Claude Agent SDK and Remotion"
**Routing Preference**: auto: good | allow free: yes
<!-- Options: auto: free|cheap|good|genius | allow free: yes|no | OR specific: harness/model -->

---

## Overview

A visual video builder that enables users to create videos through a drag-and-drop interface. Users place scene nodes (Product Showcase, Text Overlay, Call to Action, etc.) on an xyflow canvas, connect them in sequence, and generate rendered MP4 videos. The system uses Claude Agent SDK with the Remotion skill to intelligently generate Remotion React components, which are then rendered into final video output.

**User Value Proposition**: Users can create professional videos without writing code or learning complex video editing software. The visual workflow paradigm they already understand from the existing workflow builder transfers directly to video creation.

**Problem Being Solved**: Traditional video creation requires either expensive software expertise or significant development time to build code-based solutions. This feature bridges that gap by leveraging AI to translate visual intentions into production-quality video code.

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Basic Scene Canvas Setup (Priority: P1)

User opens the video builder, sees an empty canvas, and can drag a basic scene node (like "Text Overlay") from a sidebar onto the canvas. The node displays configurable properties in a panel.

**Why this priority**: This is the foundation of the entire feature. Without a working canvas with draggable scene nodes, no other functionality is possible. This establishes the core UI paradigm.

**Independent Test**: Can be fully tested by loading the video builder page, dragging a single node onto the canvas, and verifying it renders with editable properties. Delivers immediate value as users can start exploring the interface.

**Acceptance Scenarios**:

1. **Given** a user on the video builder page, **When** they view the sidebar, **Then** they see a list of available scene node types (Text Overlay, Product Showcase, Call to Action, Transition)
2. **Given** a user viewing the sidebar, **When** they drag a "Text Overlay" node onto the canvas, **Then** the node appears at the drop location with default properties
3. **Given** a node on the canvas, **When** the user clicks on it, **Then** a properties panel appears showing configurable options (text content, font, animation style, duration)
4. **Given** a node with open properties panel, **When** the user modifies a property value, **Then** the node preview updates to reflect the change

---

### User Story 2 - Scene Node Connection and Sequencing (Priority: P1)

User places multiple scene nodes on the canvas and connects them with edges to define the video sequence order. The system validates that connections form a valid linear sequence.

**Why this priority**: Video is inherently sequential. Users must be able to define the order of scenes to create meaningful output. This is co-priority with Story 1 as both are essential for MVP.

**Independent Test**: Can be tested by placing three nodes on the canvas, connecting them in sequence, and verifying the connection order is captured correctly in the workflow data structure.

**Acceptance Scenarios**:

1. **Given** two scene nodes on the canvas, **When** the user drags a connection from node A's output handle to node B's input handle, **Then** an edge is created linking the nodes in sequence
2. **Given** three connected nodes (A -> B -> C), **When** the user inspects the workflow structure, **Then** the sequence order is preserved as [A, B, C]
3. **Given** a node with no incoming connection, **When** the user attempts to generate video, **Then** the system identifies it as the starting scene
4. **Given** multiple disconnected nodes, **When** the user attempts to generate video, **Then** the system warns about orphaned nodes not included in the sequence

---

### User Story 3 - Workflow to Video Generation Request (Priority: P2)

User completes their scene layout, clicks "Generate Video", and the system serializes the workflow into a structured JSON format and initiates the video generation process.

**Why this priority**: This bridges the visual builder to the generation backend. Without this, users have a nice editor but no output. Dependent on Stories 1 and 2.

**Independent Test**: Can be tested by building a simple 2-node workflow, clicking generate, and verifying the API receives a correctly structured JSON payload representing the workflow.

**Acceptance Scenarios**:

1. **Given** a valid workflow with connected scenes, **When** the user clicks "Generate Video", **Then** the workflow is serialized to JSON containing all scene configurations and sequence order
2. **Given** a workflow being serialized, **When** the JSON is created, **Then** each node includes: type, properties, position in sequence, duration, and transition settings
3. **Given** the generate button clicked, **When** serialization completes, **Then** an API request is sent to the video generation endpoint with the workflow JSON
4. **Given** a generation request sent, **When** the server receives it, **Then** a job ID is returned and the UI shows a "Generating..." status

---

### User Story 4 - Claude Agent SDK Integration for Code Generation (Priority: P2)

The backend receives the workflow JSON, creates an isolated workspace with a Remotion project template, and invokes Claude Agent SDK with the Remotion skill to generate the composition code.

**Why this priority**: This is the core intelligence of the system. Without Claude generating the Remotion code, users would need a complex hand-written code generator. This is the key differentiator.

**Independent Test**: Can be tested by sending a workflow JSON to the generation API and verifying that a Remotion composition file is created in the workspace directory with valid React/Remotion code.

**Acceptance Scenarios**:

1. **Given** a workflow JSON received by the backend, **When** processing begins, **Then** a new isolated workspace directory is created with the Remotion project template
2. **Given** a workspace created, **When** Claude Agent SDK is invoked, **Then** it receives a prompt describing the video requirements derived from the workflow JSON
3. **Given** Claude invoked with Remotion skill enabled, **When** it processes the prompt, **Then** it reads the skill's best practices files and generates compliant Remotion React components
4. **Given** Claude generating code, **When** it writes component files, **Then** each scene type maps to a corresponding Remotion composition component
5. **Given** code generation complete, **When** validation runs, **Then** the generated code passes TypeScript type checking

---

### User Story 5 - Video Rendering and Delivery (Priority: P2)

After Claude generates valid Remotion code, the system triggers Remotion's render command to produce an MP4 file, stores it, and returns the URL to the frontend.

**Why this priority**: This completes the generation loop. Users need actual video output to receive value. Dependent on Story 4.

**Independent Test**: Can be tested by providing pre-generated valid Remotion code, triggering the render process, and verifying an MP4 file is produced and accessible via URL.

**Acceptance Scenarios**:

1. **Given** valid Remotion composition code in a workspace, **When** rendering is triggered, **Then** the Remotion CLI render command is executed with appropriate output settings
2. **Given** render command executing, **When** rendering completes successfully, **Then** an MP4 file is produced in the output directory
3. **Given** an MP4 file produced, **When** storage upload completes, **Then** a publicly accessible URL is generated for the video
4. **Given** the video URL generated, **When** the frontend polls for completion, **Then** it receives the URL and displays the video in a preview player
5. **Given** a render in progress, **When** the user views the UI, **Then** they see progress indication (percentage or stage)

---

### User Story 6 - Scene Node Types: Text Overlay (Priority: P3)

The Text Overlay scene node allows users to configure headline text, subtext, font selection, animation style (fade, slide, typewriter), text position, and background color.

**Why this priority**: This is a fundamental scene type that demonstrates the full configuration-to-video flow. Lower priority as basic canvas functionality (P1) must work first.

**Independent Test**: Can be tested by creating a single Text Overlay node with specific properties, generating video, and verifying the output contains the configured text with correct styling and animation.

**Acceptance Scenarios**:

1. **Given** a Text Overlay node on canvas, **When** user opens properties, **Then** they can configure: headline, subtext, font family, font size, text color, background color, position, animation type, duration
2. **Given** headline text configured, **When** user enters "Welcome", **Then** the preview in the node thumbnail updates to show "Welcome"
3. **Given** animation type set to "typewriter", **When** video is generated, **Then** the text appears character by character in the output
4. **Given** position set to "center", **When** video is generated, **Then** the text is horizontally and vertically centered in the frame

---

### User Story 7 - Scene Node Types: Product Showcase (Priority: P3)

The Product Showcase scene node allows users to display a product image with configurable animations (zoom, rotate, pan), background, overlay text, and timing.

**Why this priority**: E-commerce and marketing videos are a primary use case. This scene type enables product-focused content.

**Independent Test**: Can be tested by creating a Product Showcase node with an image URL and animation settings, generating video, and verifying the image displays with the correct animation.

**Acceptance Scenarios**:

1. **Given** a Product Showcase node, **When** user opens properties, **Then** they can configure: image URL, animation type (zoom-in, zoom-out, pan-left, pan-right, rotate), animation duration, background color, overlay text
2. **Given** an image URL provided, **When** the user saves the property, **Then** the node thumbnail displays a preview of the image
3. **Given** animation set to "zoom-in", **When** video is generated, **Then** the image starts at a smaller scale and zooms to full size over the duration
4. **Given** overlay text configured, **When** video is generated, **Then** the text appears overlaid on the product image at the configured position

---

### User Story 8 - Scene Node Types: Call to Action (Priority: P3)

The Call to Action scene node displays a prominent button-style message with customizable text, colors, and pulsing/attention-grabbing animations.

**Why this priority**: Marketing videos need strong CTAs. This enables users to create effective video endings.

**Independent Test**: Can be tested by creating a CTA node with button text and animation, generating video, and verifying the CTA displays with attention-grabbing animation.

**Acceptance Scenarios**:

1. **Given** a Call to Action node, **When** user opens properties, **Then** they can configure: button text, button color, text color, animation style (pulse, glow, bounce), background, duration
2. **Given** animation set to "pulse", **When** video is generated, **Then** the CTA element pulsates to draw attention
3. **Given** button text "Shop Now", **When** video is generated, **Then** the text "Shop Now" appears in a button-styled container

---

### User Story 9 - Scene Transitions (Priority: P3)

Users can configure transitions between scenes (fade, slide, wipe, dissolve) by clicking on the edge connecting two nodes.

**Why this priority**: Professional videos need smooth transitions. This enhances output quality but is not essential for MVP.

**Independent Test**: Can be tested by creating two connected nodes, configuring a fade transition on the edge, generating video, and verifying the scenes transition with a fade effect.

**Acceptance Scenarios**:

1. **Given** an edge connecting two scenes, **When** user clicks on the edge, **Then** a transition configuration panel appears
2. **Given** transition panel open, **When** user selects "fade", **Then** the transition type is saved to the edge data
3. **Given** a fade transition configured, **When** video is generated, **Then** scene A fades out while scene B fades in over the transition duration
4. **Given** no transition configured, **When** video is generated, **Then** scenes cut directly without transition effect

---

### User Story 10 - Video Preview in Editor (Priority: P4)

Before full generation, users can preview their video directly in the editor using Remotion Player component for quick iteration.

**Why this priority**: This is a quality-of-life improvement that speeds up iteration but isn't required for the core flow.

**Independent Test**: Can be tested by building a workflow and clicking "Preview" to see a real-time preview without triggering full render.

**Acceptance Scenarios**:

1. **Given** a valid workflow, **When** user clicks "Preview", **Then** a Remotion Player component loads showing the video composition
2. **Given** the preview playing, **When** user modifies a node property, **Then** the preview updates to reflect the change
3. **Given** the preview playing, **When** user clicks play/pause controls, **Then** playback responds accordingly

---

### Edge Cases

- What happens when the user drags an unsupported file type as an image URL?
  - System validates URL and shows error for unsupported formats
- What happens when Claude Agent SDK fails to generate valid code after multiple attempts?
  - System returns error with user-friendly message, logs details for debugging
- What happens when Remotion render fails due to invalid composition?
  - System captures error output, presents actionable feedback to user
- What happens when the workspace disk space is exhausted?
  - System detects storage limit and fails gracefully before partial writes
- What happens when the user disconnects during a long render?
  - Job continues server-side; user can retrieve result on reconnect via job ID
- What happens when nodes have circular connections?
  - Validation rejects circular references before generation
- What happens when a scene has 0-second duration?
  - Validation enforces minimum duration (e.g., 0.5 seconds)

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST provide a canvas-based editor using xyflow/React Flow for placing scene nodes
- **FR-002**: System MUST support dragging scene nodes from a sidebar onto the canvas
- **FR-003**: System MUST allow connecting scene nodes via edges to define sequence order
- **FR-004**: System MUST provide a properties panel for configuring node-specific settings
- **FR-005**: System MUST serialize workflow canvas to structured JSON for generation
- **FR-006**: System MUST create isolated workspace directories for each video generation request
- **FR-007**: System MUST invoke Claude Agent SDK with Remotion skill enabled for code generation
- **FR-008**: System MUST validate generated Remotion code before rendering
- **FR-009**: System MUST execute Remotion CLI to render MP4 from generated compositions
- **FR-010**: System MUST store rendered videos and return accessible URLs
- **FR-011**: System MUST provide progress feedback during generation and rendering
- **FR-012**: System MUST support at minimum these scene types: Text Overlay, Product Showcase, Call to Action
- **FR-013**: System MUST support configurable transitions between scenes
- **FR-014**: System MUST validate workflow before generation (connected nodes, valid sequence, no cycles)
- **FR-015**: System MUST clean up workspace directories after successful render or configurable timeout
- **FR-016**: System MUST handle concurrent generation requests without conflicts (workspace isolation)

### Non-Functional Requirements

- **NFR-001**: Video generation (Claude + Render) SHOULD complete within 5 minutes for a 60-second video
- **NFR-002**: System SHOULD support up to 10 concurrent video generation jobs
- **NFR-003**: Workspace cleanup SHOULD occur within 1 hour of job completion
- **NFR-004**: Editor SHOULD load and be interactive within 3 seconds

### Key Entities

- **VideoWorkflow**: Represents the complete canvas state including all nodes, edges, and global settings (name, output resolution, frame rate)
- **SceneNode**: A single scene in the video with type, configuration properties, position on canvas, duration, and relationships to other nodes
- **SceneEdge**: Connection between two nodes defining sequence order and optional transition configuration
- **VideoJob**: A generation request tracking status (pending, generating, rendering, complete, failed), workspace path, result URL, and timestamps
- **SceneTemplate**: Predefined configurations for scene types defining available properties and defaults

---

## Test Strategy (MANDATORY)

### Unit Test Approach

- Workflow serialization logic (canvas state to JSON)
- Workflow validation (cycle detection, sequence extraction, property validation)
- Scene configuration validation (required fields, value ranges, URL formats)
- Prompt generation (workflow JSON to Claude prompt conversion)
- Job status state machine transitions

### Integration Test Scenarios

- Full generation flow: Canvas build -> Serialize -> API call -> Claude generation -> Render -> URL return
- Workspace lifecycle: Creation -> Code writing -> Render -> Cleanup
- Claude Agent SDK invocation with mocked responses
- Remotion render process with sample composition
- Concurrent job handling (multiple requests don't interfere)

### Edge Case Tests

- Empty workflow (no nodes)
- Single node workflow (valid minimal case)
- Disconnected nodes (orphan detection)
- Circular connections (cycle rejection)
- Invalid image URLs (validation failure)
- Very long text content (truncation or error handling)
- Zero-duration scenes (validation rejection)
- Maximum nodes limit (if any)
- Claude generation timeout
- Render process crash recovery
- Disk space exhaustion handling

### Test Data Requirements

- Sample workflow JSON fixtures for various configurations
- Mock Claude responses (both success and error cases)
- Sample Remotion compositions for render testing
- Invalid workflow fixtures for validation testing
- Image URLs (both valid and invalid formats)

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can create a 3-scene video workflow in under 5 minutes using drag-and-drop
- **SC-002**: 90% of generation requests complete successfully (valid MP4 produced)
- **SC-003**: Generated videos match the visual intent specified in the workflow (scene order, content, timing accurate)
- **SC-004**: System handles 10 concurrent generation requests without failures or significant slowdown
- **SC-005**: Users can iterate on a video (modify and regenerate) at least 5 times without manual cleanup
- **SC-006**: No orphaned workspace directories remain after 24 hours

---

## Dependencies

### External Systems

- **Claude Agent SDK**: Required for AI-powered code generation
- **Remotion**: Required for React-based video composition and rendering
- **File Storage**: Required for storing rendered MP4 files (e.g., S3, local storage)
- **Node.js Runtime**: Required for Remotion CLI execution

### Prerequisites

- Remotion project template must be created and available for workspace cloning
- Claude Agent SDK must be configured with API credentials
- Remotion skill files must be available in the expected location
- Storage bucket/directory must be configured with appropriate permissions

### Assumptions

- Claude has sufficient knowledge of Remotion to generate valid compositions when guided by the skill
- The existing xyflow-based workflow canvas can be extended for video scene nodes
- Server has sufficient resources to run Remotion renders (CPU, memory, disk)
- Users have stable network connections for file uploads and video downloads
- Generated videos will be relatively short (under 5 minutes) for initial release

---

## Out of Scope

### Explicitly Not Included

- Audio track support (background music, voiceovers) - future enhancement
- Video clip import (only images and text in v1)
- Real-time collaborative editing
- Video templates marketplace
- Custom font uploads (only system/web fonts)
- Mobile editor interface
- Video analytics (view counts, engagement)
- Direct social media publishing
- Version history for workflows
- Undo/redo in the editor

### Future Considerations

- Audio integration (v2)
- Video clip scenes (v2)
- Custom branding/watermarks (v2)
- Batch video generation from data sources (v3)
- AI-generated scene suggestions based on product data (v3)
