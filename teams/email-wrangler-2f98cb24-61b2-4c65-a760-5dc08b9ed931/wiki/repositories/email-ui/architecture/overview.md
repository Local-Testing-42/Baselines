---
type: architecture
title: Architecture Overview
description: High-level frontend architecture, session management, and view routing in ccais-email-platform-web.
tags: [architecture, frontend, routing, session, authentication, api, client]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-18T13:33:39.849Z
sources:
  - id: openwiki-source-6ce26fe90f055e78a63e23dd
    resource: repo://src/api/client.ts
  - id: openwiki-source-54631e6ebf1d3b815c4a5eed
    resource: repo://src/App.tsx
  - id: openwiki-source-0f687409ee032bfa8e5319d4
    resource: repo://src/auth/session.tsx
generated: { by: "openwiki/0.7.2", at: "2026-12-18T13:33:39.849Z" }
---

# Architecture Overview

`ccais-email-platform-web` is a React single-page application built with Vite and TypeScript. It serves as the primary operator dashboard, workflow builder, simulation runner, and administration console for the CCAIS Email Platform. 

This page documents the high-level frontend architecture, session management, API communication patterns, and top-level view routing.

## System Architecture

The frontend client communicates with the backend API (`ccais-email-platform-api`) over HTTP/REST using typed request/response wrappers and Bearer token authentication stored in local storage.

```mermaid
graph TD
    subgraph Browser [Browser / React SPA]
        App[App.tsx] --> Session[SessionProvider / useSession]
        Session --> AuthCheck[Token & whoami Check]
        App --> Onboarding[OnboardingView]
        App --> Sidebar[FlowSidebar]
        App --> AdminView[AdminView]
        App --> UserView[UserView]
    end

    subgraph APIClient [src/api/client.ts]
        APIClientReq[Typed Request Wrapper] -->|Bearer Token| HTTP[fetch / REST]
    end

    subgraph Backend [ccais-email-platform-api]
        FastAPI[FastAPI Backend]
    end

    App -.-> APIClient
    HTTP --> FastAPI
```

## Session Management & Principal Roles

Session management is centralized in `src/auth/session.tsx` via React Context (`SessionContext` and the `useSession` hook).

- **Token Storage**: Upon successful login, the authentication token is persisted in `localStorage` under `ccais_token`. Helper functions `getToken`, `setToken`, and `clearToken` manage this persistence (`src/api/client.ts`).
- **Principal Lifecycle**: When the application mounts, `SessionProvider` checks for an existing token and calls `api.whoami()`. If valid, the principal object is populated into state. If invalid or expired, the token is cleared and `principal` is set to `null`.
- **Principal Roles**:
  - `user`: Standard operator who can build flows, manage mailboxes, execute dry runs, and review runs.
  - `admin`: Elevated operator who inherits administrative privileges, enabling access to global administrative views (`AdminView`).

```mermaid
sequenceDiagram
    participant App as App.tsx / SessionProvider
    participant Client as api/client.ts
    participant Backend as FastAPI Backend

    App->>Client: getToken()
    alt Token exists
        App->>Backend: GET /whoami (Bearer Token)
        Backend-->>App: Principal (email, role, name, groups)
        App->>App: Set principal in SessionState
    else No token
        App->>App: principal = null, loading = false
    end
```

## State Flow & View Routing

The root component `src/App.tsx` coordinates top-level application state, mailbox onboarding checks, sidebar navigation selection, and view rendering:

1. **Loading & Authentication**: While session state or initial mailbox checks are loading, a loading spinner is displayed. If `principal` is `null`, the application renders `LoginView`.
2. **Onboarding Check**: For authenticated users, `App` queries `api.myMailboxes()`. If no mailboxes are configured (`mailboxes.length === 0`), `OnboardingView` is rendered to prompt the user to link a mailbox before accessing workflows.
3. **Sidebar & Workspace Routing**: Once onboarded, the application renders the `FlowSidebar` and the primary content area (`main`), governed by `sidebarSelection`:
   - **Admin View**: If `sidebarSelection.kind === "admin"` and the principal has role `"admin"`, `AdminView` is rendered.
   - **User View**: Otherwise, `UserView` is rendered with the appropriate workspace selection (e.g., flow manager, node inspector, run history, inbox simulator).

```mermaid
graph TD
    Start([App Mount]) --> CheckSession{Session Loading?}
    CheckSession -->|Yes| Loading[Loading Indicator]
    CheckSession -->|No| CheckAuth{Principal Exists?}
    
    CheckAuth -->|No| Login[LoginView]
    CheckAuth -->|Yes| CheckMailbox{Mailboxes Empty?}
    
    CheckMailbox -->|Yes| Onboard[OnboardingView]
    CheckMailbox -->|No| RenderApp[App Shell + FlowSidebar]
    
    RenderApp --> CheckAdminSelection{sidebarSelection == admin & isAdmin?}
    CheckAdminSelection -->|Yes| Admin[AdminView]
    CheckAdminSelection -->|No| User[UserView]
```

## API Client & Authentication

All HTTP interactions are mediated by `src/api/client.ts`. Key mechanisms include:
- **Base URL Resolution**: Configured via `VITE_API_BASE_URL` with a fallback to `http://localhost:8000`.
- **Automatic Authorization Headers**: Every request automatically injects `Authorization: Bearer <token>` if a token is present in local storage.
- **Error Normalization**: `formatErrorDetail` and `errorMessageFrom` parse FastAPI error responses—handling string messages, 422 validation error arrays, and structured connection-safety guard problems—into readable user-facing messages.
- **Typed Endpoints**: Methods like `api.whoami()`, `api.login()`, `api.myMailboxes()`, `api.listFlows()`, and `api.executeDryRun()` provide strongly-typed payloads matching definitions in `src/types.ts`.
