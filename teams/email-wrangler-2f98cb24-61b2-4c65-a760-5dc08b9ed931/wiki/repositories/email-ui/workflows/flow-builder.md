---
type: concept
title: Visual Flow Builder Workflow
description: React Flow drag-and-drop builder, node palette, configuration panels, and multi-layer validation rules.
tags: [flow-builder, react-flow, node-palette, validation, templates]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-18T13:33:39.849Z
sources:
  - id: openwiki-source-badc6bd270612bb9fe1e9dd8
    resource: repo://src/builder/connectionRules.ts
  - id: openwiki-source-90fe35518a020fdd1667caf8
    resource: repo://src/builder/connectionSpec.json
  - id: openwiki-source-d6ae76093c7641faab79047b
    resource: repo://src/builder/FlowCanvas.tsx
  - id: openwiki-source-8524ba7579aab134c9ad5e6c
    resource: repo://src/builder/NodeConfigPanel.tsx
  - id: openwiki-source-5c782ab379a0a064def3461f
    resource: repo://src/builder/nodes.tsx
  - id: openwiki-source-d2003edc57116e6db297a79e
    resource: repo://src/builder/palette.ts
  - id: openwiki-source-58903132f8865fc981a818b4
    resource: repo://src/builder/validateFlow.ts
  - id: openwiki-source-a6cd50e4f786c3c14ee4b7ae
    resource: repo://src/components/CcaisTemplatesView.tsx
  - id: openwiki-source-2077e0eaacf6d83a8f8e3c10
    resource: repo://src/components/TemplateManager.tsx
generated: { by: "openwiki/0.7.2", at: "2026-12-18T13:33:39.849Z" }
---

# Visual Flow Builder Workflow

The **Visual Flow Builder** is an interactive, drag-and-drop React Flow workflow designer within OpenWiki's email-processing and agent automation suite. It allows operators and developers to construct, configure, validate, and dry-run automation pipelines without manual JSON editing.

---

## Architecture & Subsystem Entrypoints

The builder subsystem resides in `src/builder/` and is integrated into the application views via the template and flow management components.

- **`FlowCanvas.tsx`**: The main React Flow workspace wrapping `ReactFlowProvider` and `Canvas`. Manages node and edge state, drag-and-drop dropping, live connection handles, and drop target dimming [repo://src/builder/FlowCanvas.tsx].
- **`NodePalette.tsx` & `palette.ts`**: Defines available node kinds, categories (`Triggers`, `Flow Control`, `AI`, `Tools`, `Actions`), field definitions, and default configurations [repo://src/builder/palette.ts].
- **`nodes.tsx`**: Custom React Flow node components (`PlatformNode`) supporting token usage badges, run status indicators, input/output badges, and custom handle layouts (e.g. parallel fork branches, loop body/done outputs, AI model/tool attachment ports) [repo://src/builder/nodes.tsx].
- **`NodeConfigPanel.tsx`**: The right sidebar inspection and configuration panel. Displays editable fields based on `palette.ts` schemas, live LLM model pickers, RAG collection selectors, and node I/O state (`hasIo`) captured during dry-runs [repo://src/builder/NodeConfigPanel.tsx].
- **`validateFlow.ts` & `FlowProblems.tsx`**: Whole-graph validation rules checking for cycles, unreachable nodes, orphan joins, and concurrency budgets, displaying errors and warnings above the canvas [repo://src/builder/validateFlow.ts#L1-L30, repo://src/builder/FlowProblems.tsx].
- **`connectionRules.ts` & `connectionSpec.json`**: Pairwise connection safety rules (Phase 1) interpreting canonical port specifications (`control`, `model`, `tool`) [repo://src/builder/connectionRules.ts, repo://src/builder/connectionSpec.json].
- **Drawers & Helpers**: `EditorHelpDrawer.tsx` (in-app guidance) and `RunResultsDrawer.tsx` (dry-run output inspection) [repo://src/builder/EditorHelpDrawer.tsx, repo://src/builder/RunResultsDrawer.tsx].
- **Templates & Forking**: `TemplateManager.tsx` and `CcaisTemplatesView.tsx` handle loading, managing, and forking starter flows into user workspaces or teams [repo://src/components/TemplateManager.tsx, repo://src/components/CcaisTemplatesView.tsx].

---

## Node Data Flow and Configuration Lifecycle

```mermaid
sequenceDiagram
    participant User as Operator
    participant Palette as NodePalette / palette.ts
    participant Canvas as FlowCanvas / ReactFlow
    participant Rules as connectionRules.ts / validateFlow.ts
    participant Panel as NodeConfigPanel.tsx
    participant Backend as API Client / Engine

    User->>Palette: Drag node kind (e.g., ai, filter, parallel)
    Palette->>Canvas: onDrop event with node type & default config
    Canvas->>Rules: canConnect / isValidConnection check
    Rules-->>Canvas: Allow or block edge creation
    User->>Canvas: Click node
    Canvas->>Panel: onSelectNode(id)
    Panel->>User: Display form fields & I/O snapshot
    User->>Panel: Update config field or label
    Panel->>Canvas: onChange patch
    User->>Backend: Click Save / Run Dry-Run
    Backend->>Rules: validateFlow graph-level check
    Rules-->>Backend: Return errors or warnings
```

*Figure 1: Node creation, connection validation, configuration lifecycle, and save/run flow.*

---

## Node Types and Configuration Schema

Nodes are categorized into five functional groups defined in `src/builder/palette.ts`:

1. **Triggers**: `schedule`, `trigger` (mailbox folders).
2. **Flow Control**: `filter`, `parallel`, `join`, `loop`, `router`, `classifier`.
3. **AI**: `ai` (LLM prompt hub with model and tool binding ports).
4. **Tools**: `llm_model`, `tool_mailbox_search`, `tool_get_message`, `tool_list_folders`, `embed_rag`.
5. **Actions**: `reply`, `file_message`, `label`, `slack`.

### Connection Specification & Rules

Connection safety operates in two distinct layers:
- **Phase 1 (Pairwise)**: `connectionRules.ts` reads `connectionSpec.json` to ensure handles connect only between compatible port types (`control` to `control`, `model` to `model`, `tool` to `tool`). It enforces maximum edge limits (e.g., `maxEdges: 1` on AI model inputs and Join input handles) and prevents control-flow cycles [repo://src/builder/connectionRules.ts, repo://src/builder/connectionSpec.json].
- **Phase 2 (Whole-Graph)**: `validateFlow.ts` inspects the entire flow document to flag structural issues (e.g., orphan joins without matching parallels, control loops, or exceeding global execution budgets such as `MAX_TOTAL_BRANCHES = 8` and `MAX_TOTAL_LOOP_ITERATIONS = 200`) [repo://src/builder/validateFlow.ts#L31-L35]. Errors block Save/Run actions, while warnings provide advisories [repo://src/builder/validateFlow.ts#L22-L30].

---

## Templates and Forking

Starter templates and official CCAIS flows are loaded and instantiated via:
- **`TemplateManager.tsx`**: Generic management component for prompt, reply, and classification templates with RichText support [repo://src/components/TemplateManager.tsx].
- **`CcaisTemplatesView.tsx`**: Gallery view allowing operators to preview official React Flow starter templates and fork them directly into their active workspace or share them with specific teams via API calls (`api.createFlow` and `api.shareFlowToTeam`) [repo://src/components/CcaisTemplatesView.tsx#L85-L102].
