---
type: operations
title: Admin Management & Template Gallery
description: Administrative portal and template gallery for managing mailboxes, global flows, team collaboration, and CCAIS workflow templates.
tags: [admin, management, templates, mailboxes, flows, teams, workspace]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-18T13:33:39.849Z
sources:
  - id: openwiki-source-a6cd50e4f786c3c14ee4b7ae
    resource: repo://src/components/CcaisTemplatesView.tsx
  - id: openwiki-source-6917169785efb4c4aafa7f1e
    resource: repo://src/views/AdminView.tsx
generated: { by: "openwiki/0.7.2", at: "2026-12-18T13:33:39.849Z" }
---

# Admin Management & Template Gallery

The **Admin Management & Template Gallery** provides elevated operators and workspace users with centralized administrative oversight and workflow templating capabilities. Administrative features (implemented in `AdminView.tsx`) empower operators with role `"admin"` to inspect and manage integrated mailboxes and flows across all tenants. Simultaneously, the CCAIS template gallery (`CcaisTemplatesView.tsx` and `TemplateManager.tsx`) enables users and teams to preview official workflow blueprints and fork them directly into personal workspaces or shared team destinations.

## Architecture & Component Overview

```mermaid
graph TD
    subgraph Views [Views & Components]
        Admin[AdminView.tsx] -->|Tenant Oversight| Mailboxes[Integrated Mailboxes]
        Admin -->|Global Oversight| Flows[Flows Across All Tenants]
        Admin -->|Gallery Listing| Templates[Template Gallery]
        
        CcaisTemplates[CcaisTemplatesView.tsx] --> Preview[ReactFlow Preview]
        CcaisTemplates --> Fork[Fork Workflow & Share to Team]
    end

    subgraph API [API Client]
        APIClient[src/api/client.ts] -->|GET /mailboxes /flows /templates| Backend[FastAPI Backend]
    end

    Admin -.-> APIClient
    CcaisTemplates -.-> APIClient
```

## Administrative Oversight (`AdminView.tsx`)

The `AdminView` component serves as the central control plane for operators holding the `"admin"` role. When loaded, it asynchronously fetches system-wide resources via three parallel API calls:

1. **Integrated Mailboxes (`api.listMailboxes()`)**: Displays all registered mailboxes across tenants, showing email addresses, associated tenant identifiers (`tenant_id`), and integration status (`integrated` vs `pending`).
2. **Flows Across All Tenants (`api.listFlows()`)**: Enumerates all workflows configured across the platform, displaying workflow names, associated mailbox emails, active status (`active` vs `draft`), and last updated timestamps.
3. **CCAIS Template Gallery (`api.listTemplates()`)**: Lists official CCAIS starter flows available for operators and users.

### Security & Role Guard

Access to `AdminView` is guarded at the routing and session layer (`App.tsx` and `SessionProvider`). Only principals where `principal.role === "admin"` and `sidebarSelection.kind === "admin"` are permitted to render the view. Standard users (`role === "user"`) navigating to the admin section are routed to standard user views (`UserView`).

## CCAIS Template Gallery & Forking (`CcaisTemplatesView.tsx`)

The CCAIS template gallery allows users to discover, inspect, and reuse expert-crafted workflow blueprints.

### Key Capabilities
- **Read-Only Flow Preview**: Utilizing `ReactFlow` with disabled interactivity (`nodesDraggable={false}`, `nodesConnectable={false}`, `elementsSelectable={false}`), `TemplatePreview` renders an exact thumbnail graph of nodes and edges for each template.
- **Destination Selection**: When forking a template, users can choose to instantiate the flow in **My workspace** or assign it directly to a collaborative **Team** (`teams`).
- **Inbox Association**: Users select an active inbox (`mailboxes`) to bind to the newly forged workflow.
- **Forking Execution**: Upon triggering the fork action (`api.createFlow`), the backend instantiates a new flow document. If a team destination is selected, `api.shareFlowToTeam(teamId, flow.id)` links the workflow to the specified team.

## Team Management & Refresh Workflow (`refreshTeams`)

Team collaboration relies on multi-tenant team structures (`Team`, `TeamMemberSummary`) that govern shared workflow access and collaborative inbox triage.
- **`refreshTeams`**: Throughout the application state lifecycle (managed in `App.tsx` and workspace views), teams are periodically fetched or refreshed to ensure active membership, team-shared workflows, and permission boundaries remain synchronized with backend state.
- **Flow Sharing**: Workflows created or forked into a team are shared via team-flow association endpoints, allowing all authorized team members to inspect, modify, and monitor executions.

## Operational Diagnostics & Failure Handling

- **Load Failures**: If network calls to `listMailboxes`, `listFlows`, or `listTemplates` fail during mount, error states are caught and surfaced via standard error banners (`banner banner-err`).
- **Empty States**: Graceful fallback states ("No mailboxes yet", "No flows yet", "No templates seeded") ensure robust operator UX when tenants or catalogs are uninitialized.
