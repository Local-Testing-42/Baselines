---
type: workflow
title: Dry-Run Execution & Mailbox Management
description: Detailed documentation of the dry-run test execution workflow, run results visualization, mailbox preloads, and folder tree management.
tags: [dry-run, mailbox, run-results, workflow, flow-builder, ui]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-18T13:33:39.849Z
sources:
  - id: openwiki-source-1b20c14c3512eb67e26bca41
    resource: repo://src/builder/RunResultsDrawer.tsx
  - id: openwiki-source-5635d3f03d44fee8037f46ac
    resource: repo://src/components/AddInboxWizard.tsx
  - id: openwiki-source-c26e0d3984283963ffbd856c
    resource: repo://src/components/FolderTree.tsx
  - id: openwiki-source-51ee636fef15c4e012d35a72
    resource: repo://src/components/MailboxView.tsx
  - id: openwiki-source-c893d1f4b239c13323c1fd82
    resource: repo://src/components/RunHistoryView.tsx
  - id: openwiki-source-539ab3df32d26c2a9bcd3df4
    resource: repo://src/components/RunResults.tsx
generated: { by: "openwiki/0.7.2", at: "2026-12-18T13:33:39.849Z" }
---

# Dry-Run Execution & Mailbox Management

The OpenWiki flow builder and integration environment features a comprehensive dry-run test execution engine, run results visualization system, and mailbox preload management tool. These subsystems enable developers and administrators to link Microsoft Graph mailboxes, inspect folder hierarchies and message counts, trigger dry-run executions from visual flows, and inspect detailed simulation outputs—including daily digests, categorized messages, simulated file/reply actions, and step-by-step node execution logs.

## Architecture and Component Ownership

Dry-run execution and mailbox management are implemented across several frontend views, drawer components, API client helpers, and backend endpoints:

- **Mailbox Management (`MailboxView.tsx`, `FolderTree.tsx`, `AddInboxWizard.tsx`)**: Manages integrated mailbox selection, status verification, folder tree preloads, and hierarchical subfolder lazy-loading.
- **Dry-Run & Run History (`RunResults.tsx`, `RunResultsDrawer.tsx`, `RunHistoryView.tsx`)**: Renders live or historical execution results, including summary pills, schedule simulations, RAG indexing metrics, categorized messages, simulated file/reply actions, and node logs.
- **API Client (`src/api/client.ts`)**: Encapsulates endpoints for mailbox checking, verification, folder tree preloading, flow execution, and run retrieval.

## Dry-Run Execution Workflow

When a flow is built or edited in the flow builder, users can trigger a dry-run execution. The request invokes the backend flow runner with sample mailbox data or selected inbox context, returning a comprehensive execution result payload.

```sequence
sequenceDiagram
    autonumber
    participant U as User (UI)
    participant FB as Flow Builder / RunResultsDrawer
    participant API as API Client (api.client.ts)
    participant BE as Backend Flow Runner

    U->>FB: Click "Dry Run"
    FB->>API: executeFlow(flowSpec, mailboxId)
    API->>BE: POST /api/flows/dry-run
    Note over BE: Executes flow nodes, simulates actions, evaluates RAG & chat
    BE-->>API: RunResult (digest, messages, actions, node_log)
    API-->>FB: Return RunResult
    FB->>U: Render RunResults component in drawer
```
*Sequence of dry-run request and response rendering between the React app and backend API client.*

### Run Result Structure

The backend dry-run response includes structured diagnostic data rendered by `RunResults.tsx`:
1. **Summary Header**: Displays running status, processed message counts, and "no mail modified" or warning indicator pills.
2. **Schedule & RAG Index**: Shows whether triggers/schedules are simulated and displays RAG collection metrics (chunks, sizes, collection names).
3. **Chat Responses & Messages**: Lists LLM model usage tokens, prompt costs, categorized messages, confidence scores, and senders.
4. **Simulated Actions**: Enumerates non-destructive simulated actions (e.g., draft replies, label application, file archival).
5. **Node Execution Log**: Provides a step-by-step table tracking every node's execution ID, type, status (`ok`, `error`, `skipped`), and detailed messages.

## Mailbox Preload and Folder Management

Mailboxes are integrated via `MailboxView.tsx`, which relies on `AddInboxWizard.tsx` for multi-step verification and `FolderTree.tsx` for interactive folder hierarchies.

```flowchart TD
    subgraph Mailbox Management
        A["AddInboxWizard: Enter Email"] --> B["Check Graph Access"]
        B -->|Needs Verification| C["Send Verification Code"]
        C --> D["Verify Code & Link Inbox"]
        B -->|Already Linked / Direct| D
        D --> E["MailboxView: Active Mailbox Selected"]
        E --> F["Preload Mailbox Folders"]
        F --> G["FolderTree: Render Hierarchical Folders & Counts"]
        G -->|Expand Folder| H["Lazy Load Subfolders via api.folderChildren()"]
    end
```
*Flowchart of mailbox linking, verification, preloading, and lazy-loaded folder tree exploration.*

### Key Mailbox Operations
- **Access Check (`api.checkMailbox`)**: Validates whether the service account can reach the target mailbox via Microsoft Graph.
- **Verification (`api.sendMailboxVerification`)**: Sends a secure one-time code to confirm ownership before linking.
- **Folder Preloads**: Fetches top-level folders and item counts (`unreadItemCount`, `totalItemCount`) using Microsoft Graph sync APIs.
- **Lazy Loading**: `FolderTree.tsx` dynamically fetches subfolders on demand via `loadChildren(folderId)` when a folder node is expanded.

## Focused Testing & Verification

Dry-run execution and mailbox components are verified via integration tests covering:
- Mailbox wizard step transitions and email validation.
- Folder tree expansion, lazy-loading error boundaries, and unread count formatting.
- Run results drawer toggling and structured rendering of node logs, simulated actions, and RAG metadata.
- Run history detail loading and run log filtering.
