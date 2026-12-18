---
type: documentation
title: Quickstart & System Overview
description: Quick start guide, technology stack overview, repository layout, architecture layers, and local run instructions for the ccais-email-platform-web self-service email automation platform.
tags: [quickstart, overview, stack, repository, architecture, setup]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-18T13:33:39.849Z
sources:
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-54631e6ebf1d3b815c4a5eed
    resource: repo://src/App.tsx
  - id: openwiki-source-0f687409ee032bfa8e5319d4
    resource: repo://src/auth/session.tsx
  - id: openwiki-source-d6ae76093c7641faab79047b
    resource: repo://src/builder/FlowCanvas.tsx
  - id: openwiki-source-8524ba7579aab134c9ad5e6c
    resource: repo://src/builder/NodeConfigPanel.tsx
  - id: openwiki-source-cfa2949ff0ecd165ca812793
    resource: repo://src/builder/NodePalette.tsx
  - id: openwiki-source-d2003edc57116e6db297a79e
    resource: repo://src/builder/palette.ts
  - id: openwiki-source-539ab3df32d26c2a9bcd3df4
    resource: repo://src/components/RunResults.tsx
  - id: openwiki-source-6917169785efb4c4aafa7f1e
    resource: repo://src/views/AdminView.tsx
  - id: openwiki-source-788056b79099ec54ab70581b
    resource: repo://src/views/UserView.tsx
generated: { by: "openwiki/0.7.2", at: "2026-12-18T13:33:39.849Z" }
---

# Quickstart & System Overview

`ccais-email-platform-web` is the frontend application for the **self-service email automation platform** (Demo MVP). Built with React, TypeScript, and Vite, it integrates a drag-and-drop **React Flow** visual automation builder, mailbox management, and dry-run execution analytics. It communicates with the backend API (`ccais-email-platform-api`) to manage tenant mailboxes, visual email automation flows, templates, and execution runs.

---

## Technology Stack

- **Framework & Build Tool:** [React 18](https://react.dev) + [TypeScript](https://www.typescriptlang.org) powered by [Vite](https://vitejs.dev).
- **Flow Canvas & Visualization:** [React Flow (`reactflow`)](https://reactflow.dev) for interactive drag-and-drop node graph editing, node connection validation, and workflow layout.
- **API Communication:** Typed HTTP fetch client (`src/api/client.ts`) with Bearer token authentication and error handling.
- **Session Management:** React Context (`src/auth/session.tsx`) managing authentication state and mock PIV/SSO user roles (`user`, `admin`).
- **Styling:** Custom CSS styles (`src/styles/index.css`) with support for dark/light themes, sidebar layout toggles, node palettes, and structured run output panels.

---

## Repository Layout

```
src/
  main.tsx               App bootstrap, SessionProvider, and React Flow styles
  App.tsx                Application shell (sidebar routing, login check, onboarding flow)
  types.ts               Shared TypeScript domain types (mailboxes, flows, templates, runs, teams)
  api/
    client.ts            Typed fetch client with Bearer token header injection
  auth/
    session.tsx          Session context provider (mock PIV/SSO login, whoami check, logout)
  views/
    LoginView.tsx        Mock PIV login screen with email selector and role toggle (User / Admin)
    OnboardingView.tsx   First-run mailbox linkage and setup wizard
    UserView.tsx         Main user dashboard (mailboxes, templates, flow builder, dry-run trigger)
    AdminView.tsx        Admin management portal (mailboxes, all flows, template gallery, team config)
  builder/
    FlowCanvas.tsx       React Flow canvas (drag-and-drop, node selection, edge connection)
    Palette.tsx          Draggable node palette categorizing triggers, AI tasks, actions, and output nodes
    NodeConfigPanel.tsx  Side-panel configuration editor for selected nodes
    nodes.tsx            Custom React Flow node renderers
    palette.ts           Node definitions, configuration schemas, and field types
  components/
    FlowSidebar.tsx      Collapsible navigation sidebar
    FolderTree.tsx       Mailbox folder tree and message counts
    RunResults.tsx       Dry-run execution results (digest, categorized messages, simulated actions, node execution log)
    TemplateGalleryModal.tsx Flow template gallery modal
```

---

## Architecture Layers

The platform separates responsibilities into distinct architectural layers:

1. **App Shell & Views (`src/views/`)**:
   - **LoginView:** Simulates enterprise PIV/SSO authentication by allowing users to pick an email identity and toggle roles (`user` or `admin`).
   - **OnboardingView:** Guides first-time users through linking mailboxes to their workspace.
   - **UserView:** The core self-service workspace where users manage mailboxes, select templates, configure automation flows visually, and run dry-run tests.
   - **AdminView:** The administrative portal providing oversight of all tenant mailboxes, platform-wide flows, team definitions, and the shared template gallery.

2. **Visual Flow Builder (`src/builder/`)**:
   - **Canvas & Palette:** Users drag triggers (e.g., inbox polling), AI tasks (classification, summarization), and actions (filing, replying, digest generation) onto a React Flow canvas (`FlowCanvas.tsx`).
   - **Node Configuration:** Selecting a node opens `NodeConfigPanel.tsx`, allowing users to adjust prompt instructions, folder targets, category rules, and digest parameters defined in `palette.ts`.

3. **Mailbox Management & Folder Tree (`src/components/`)**:
   - Manages integrated Microsoft Graph mailboxes and displays folder hierarchies and item counts via `FolderTree.tsx`.

4. **Dry-Run Execution (`src/components/RunResults.tsx`)**:
   - Triggers synchronous dry-run executions against the backend API, rendering comprehensive output including markdown digests, categorized messages, simulated file/reply actions, and step-by-step node execution logs.

---

## Local Run Instructions

### Prerequisites
- **Node.js** (v18+ recommended)
- **`ccais-email-platform-api`** running locally (default `http://localhost:8000`) or configured via environment variables.

### Setup & Development Server

1. Install frontend dependencies:
   ```bash
   npm install
   ```

2. Configure environment variables (optional if using default `http://localhost:8000` API):
   ```bash
   cp .env.example .env
   # Set VITE_API_BASE_URL if the API runs on a different port/host
   ```

3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   The application will be accessible at `http://localhost:5173`.

### Demo Walkthrough
1. Start `ccais-email-platform-api`, then run `npm run dev` in this repository.
2. Sign in using the mock PIV login (choose any email and select **User** or **Admin** role).
3. If prompted, complete the **Onboarding** step to link your initial mailbox and preload folder counts (read-only Microsoft Graph).
4. Select the **ACE support sorting + digest** template (or start with a blank canvas) in the flow builder.
5. Inspect or modify node configurations in the side panel, then click **Run Dry-Run**.
6. Review the resulting daily digest, per-message classifications, and simulated file/reply actions in the run results panel.
7. Switch to the **Admin** tab if signed in as an admin to inspect global mailboxes, all tenant flows, and template definitions.

---

## Related Documentation
- [Architecture Overview](architecture/overview.md)
- [Visual Flow Builder Workflow](workflows/flow-builder.md)
- [Dry-Run Execution & Mailbox Management](workflows/dry-run-execution.md)
- [Admin Management & Template Gallery](operations/admin-management.md)
- [API Client & Domain Types](integrations/api-client.md)
