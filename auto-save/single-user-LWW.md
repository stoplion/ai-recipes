# Recipe Prompt: Single-User "Leave-Freely" Auto-Save with Idempotent Media Reconciliation

> **Use Case / Category:** CMS & Form Architecture / Single-User Offline-Tolerant Auto-Save  
> **Key Philosophies:** Zero Database Growth, Declarative Set Reconciliation, Non-Blocking Last-Write-Wins (LWW), Shell-Level Request Draining.

---

### What This Is For

This prompt provides a complete engineering recipe for building a robust, single-user content editor (forms, long-form text, and gallery/photo uploads) with a frictionless "type and walk away" auto-save experience.

Traditional naive auto-save implementations struggle with three common traps:
1. **Out-of-Order Clobbering:** Fast network packets overwriting slower, newer ones.
2. **Mutation Ledger Bloat:** Stacking thousands of audit/receipt records in SQLite just to deduplicate photo attachments and track save attempts.
3. **Modal Friction:** Blocking user workflows with Optimistic Concurrency Control (OCC) `409 Conflict` dialogs across multiple browser tabs.

This architecture solves all three by combining **client-side serialized single flights**, **declarative set-based media synchronization**, **cross-tab synchronization via `BroadcastChannel`**, and **asynchronous storage garbage collection**.

---

### Implementation Prompt

```text
Act as a Principal Software Engineer specializing in local-first, low-overhead web architectures and resilient CMS design.

Design and implement a single-user auto-save system for a web application (Vanilla JS / TypeScript frontend with a Node.js + SQLite backend) supporting text fields, rich body content, and gallery photo attachments.

### Core Architectural Directives

1. Zero Table/Ledger Growth
   - Do NOT create audit logs, mutation receipts, outbox tables, or version-history rows.
   - All state updates must modify the core entity row in-place.

2. Leave-Freely (Last-Write-Wins) Contract
   - Do NOT halt the editor with 409 Conflict modals or interactive merge dialogues.
   - The user must be able to type, attach images, and switch routes or close tabs freely.
   - Network saves apply sequentially; dirty tabs retain active user input while clean background tabs live-update.

3. Declarative Idempotent Media Set Sync
   - Decouple binary uploads from draft auto-saves ("Upload-on-Add"). When a photo is selected, upload the binary immediately to receive a stable media ID and URL.
   - Auto-save payloads must transmit the complete declarative set of media references (e.g., `media: [{ id, caption, sort_order }]`), NOT imperative delta actions (e.g., "attach photo X").
   - The backend must synchronize relational links inside a single SQLite transaction using `INSERT ... ON CONFLICT DO UPDATE` and prune unlisted IDs. Re-sending the same payload must produce an identical database state with zero duplicates.

4. Client-Side Save Controller & Outbox
   - Auto-save engine must live in application/shell memory across SPA route navigations so in-flight requests and pending buffers drain cleanly.
   - Serialized Single-Flight: At most ONE HTTP request in-flight per entity at a time. Rapid keystrokes buffer into a single `pendingData` snapshot that fires immediately once the in-flight request resolves.
   - Tab Synchronization: Use `BroadcastChannel` to notify other browser tabs on successful saves. Clean tabs absorb the new state silently; dirty tabs preserve local uncommitted text.
   - Exit Handling: Listen to `visibilitychange` (`hidden`) and fire pending saves using `fetch()` with `keepalive: true`.

5. Orphan Media Garbage Collection Cron
   - Maintain a decoupled `media_assets` table and a `post_media` join table.
   - Implement an asynchronous garbage collection cron job (runs every 24 hours) that detects unlinked media older than a 24-hour retention window.
   - The cron must delete the physical files from storage/disk first, then prune the orphaned rows from SQLite.

### Required Deliverables

1. SQLite Schema Definitions
   - Tables: `posts`, `media_assets`, and `post_media` join table with cascade behavior and indices.

2. Client-Side State Manager (`AutoSaveStore`)
   - Class/store managing debounce, dirty checking, in-flight serialization, pending snapshot queue, `BroadcastChannel` messaging, and `visibilitychange` flush.

3. Backend HTTP Endpoints & SQLite Handlers
   - `POST /api/media/upload`: Binary upload endpoint returning media metadata.
   - `PUT /api/posts/:id`: Declarative update endpoint executing text update + media upsert/prune inside a single transaction.

4. Garbage Collection Cron Function
   - Batched, safe two-phase deletion script cleaning disk binaries and orphan database records with a 24-hour grace period.

