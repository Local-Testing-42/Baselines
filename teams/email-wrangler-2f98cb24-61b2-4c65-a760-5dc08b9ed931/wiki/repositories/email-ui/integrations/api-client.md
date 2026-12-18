---
type: concept
title: API Client & Domain Types
description: Typed API client, error handling utilities, and shared TypeScript domain types powering OpenWiki interactions.
tags: [api, typescript, client, domain-types, error-handling]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-18T13:33:39.849Z
sources:
  - id: openwiki-source-6ce26fe90f055e78a63e23dd
    resource: repo://src/api/client.ts
  - id: openwiki-source-c457d3d1a63d5dc86f0da7ef
    resource: repo://src/types.ts
generated: { by: "openwiki/0.7.2", at: "2026-12-18T13:33:39.849Z" }
---

# API Client & Domain Types

The OpenWiki frontend interacts with backend services through a robust, typed API client (`src/api/client.ts`) and a comprehensive suite of TypeScript domain types (`src/types.ts`). Together, these layers ensure robust error formatting, secure session token handling, and type-safe data exchange for flows, execution runs, templates, mailboxes, and principals.

## Domain Types (`src/types.ts`)

The domain model definitions in repo://src/types.ts capture all core data structures shared across the application views, flow builder, and execution engine:

*   **Principals & Authentication**: `Principal` defines the authenticated user's profile (`email`, `role` as `"user" | "admin"`, `name`, and `groups`), while `Role` restricts roles [repo://src/types.ts#L1-L8].
*   **Flows & Flow Documents**: `Flow` represents a saved workflow (`id`, `name`, `active`, `mailbox_id`, `mailbox_email`, `owner_email`, `document`, `updated_at`, `shared_by_email`). A `FlowDocument` contains `nodes` (`FlowNode[]`) and `edges` (`FlowEdge[]`), supporting complex graph topologies with nodes having coordinates and configuration dictionaries [repo://src/types.ts#L10-L28].
*   **Runs & Execution Results**: `RunResult`, `RunMessage`, `RunAction`, `NodeLog`, `NodeIoEntry`, and `RunSummary` model the execution state, step-by-step logs, token usages, and input/output payloads of both dry runs and persisted workflow runs [repo://src/types.ts#L66-L192].
*   **Mailboxes & Folders**: `MailboxSummary`, `MyMailboxes`, `MailboxCheck`, and `Preload` handle connected IMAP/email accounts, verification flows, and hierarchical folder trees (`FolderNode`) [repo://src/types.ts#L74-L112].
*   **Teams & Templates**: `Team` and `TeamMemberSummary` manage multi-tenant team collaboration and flow sharing, whereas `Template`, `ReplyTemplate`, and `ClassificationTemplate` define reusable workflow blueprints and prompt snippets [repo://src/types.ts#L50-L64].

## API Client Implementation (`src/api/client.ts`)

The API client module encapsulates network communication against the backend base URL (`VITE_API_BASE_URL`, defaulting to `http://localhost:8000`), token persistence in `localStorage`, and structured error translation.

```mermaid
sequenceDiagram
    participant Component as UI Component
    participant Client as API Client (client.ts)
    participant Storage as Local Storage
    participant Backend as FastAPI Backend

    Component->>Client: api.request(path, options)
    Client->>Storage: getToken() (ccais_token)
    Storage-->>Client: Bearer Token
    Client->>Backend: fetch(BASE + path, { headers: { Authorization, Content-Type } })
    alt Successful Response (2xx)
        Backend-->>Client: JSON / 204 No Content
        Client-->>Component: Typed Data <T>
    else Error Response (4xx/5xx)
        Backend-->>Client: Error Response Body (detail / message / 422 array)
        Client->>Client: errorMessageFrom(body, statusText)
        Client-->>Component: Throws Error(readableMessage)
    end
```

### Token Management & Request Wrapper

- **Token Storage**: Session tokens are stored under the localStorage key `ccais_token`. Helpers `getToken()`, `setToken(token)`, and `clearToken()` manage authentication lifecycle state [repo://src/api/client.ts#L24-L34].
- **Generic `request<T>` Wrapper**: Automatically injects `Content-Type: application/json` and `Authorization: Bearer <token>` when available. It handles `204 No Content` gracefully and parses JSON responses [repo://src/api/client.ts#L89-L105].

### Error Handling & Formatting (`formatErrorDetail`)

FastAPI error responses can arrive in multiple formats: plain strings, 422 validation error arrays (`[{ msg }]`), connection safety guards (`{ message, problems: [...] }`), or nested detail objects. The `formatErrorDetail` function normalizes these shapes into readable strings [repo://src/api/client.ts#L36-L76]:

```typescript
function formatErrorDetail(detail: unknown): string | null {
  if (detail == null) return null;
  if (typeof detail === "string") return detail.trim() || null;
  if (Array.isArray(detail)) {
    const msgs = detail
      .map((item) =>
        item && typeof item === "object"
          ? String(
              (item as Record<string, unknown>).message ??
                (item as Record<string, unknown>).msg ??
                ""
            )
          : String(item ?? "")
      )
      .filter(Boolean);
    return msgs.length ? msgs.join("; ") : null;
  }
  if (typeof detail === "object") {
    const d = detail as Record<string, unknown>;
    if (Array.isArray(d.problems)) {
      const msgs = d.problems
        .map((p) =>
          p && typeof p === "object" ? String((p as Record<string, unknown>).message ?? "") : ""
        )
        .filter(Boolean);
      const combined = [typeof d.message === "string" ? d.message : "", msgs.join("; ")]
        .filter(Boolean)
        .join(" ");
      if (combined) return combined;
    }
    if (typeof d.message === "string" && d.message.trim()) return d.message.trim();
    if (d.detail !== undefined) return formatErrorDetail(d.detail);
  }
  return null;
}
```

When an error response status is non-ok, `errorMessageFrom` extracts the message via `formatErrorDetail` or falls back to the HTTP status text, throwing a clean `Error` instance that views and components can catch and display [repo://src/api/client.ts#L78-L105].

### Streaming Dry-Run Support (`dryRunStream`)

For real-time dry-run execution feedback, `dryRunStream` posts payload data to `/api/runs/dry-run/stream` and parses Server-Sent Events (SSE) using a robust chunk reader and block dispatcher (`parseSseBlock`, `dispatchSseEvent`) handling events such as `run_start`, `node_start`, `node_done`, `complete`, and `error` [repo://src/api/client.ts#L119-L302].

## Error Handling & Status Fallback across Views

Views and components consume typed API methods and wrap calls in `try / catch` blocks. When errors occur:
1. API errors thrown with formatted strings are caught and displayed in local component alert banners or error states (e.g. node configuration panels, inbox wizards, and flow management views).
2. Network or parsing exceptions gracefully fall back to default user-friendly error messages (e.g., `"Failed to load collections"`, `"Request failed"`).
3. Session invalidation (e.g. 401 Unauthorized) clears the stored token via `clearToken()` and resets auth state.
