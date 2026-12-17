# Confluo --- System Architecture

## 1. Architecture Overview

Confluo is a local-first, real-time collaborative infinite canvas with
proximity-based voice communication.

The architecture is designed around four principles:

1.  **Local-first interaction:** Editing must not wait for a server
    response.
2.  **Conflict-free synchronization:** Concurrent document updates must
    converge through Yjs.
3.  **Separation of responsibilities:** Canvas rendering, document
    state, persistence, presence, REST APIs, and audio are independent
    modules.
4.  **Incremental delivery:** Build and validate the core canvas before
    introducing collaboration infrastructure and voice.

### 1.1 High-Level Architecture

``` text
                         CONFLUO SYSTEM

┌──────────────────────────── CLIENT BROWSER ────────────────────────────┐
│                                                                        │
│  React + TypeScript UI                                                 │
│       │                                                                │
│       ├── Fabric.js Canvas                                             │
│       │      └── Custom Fabric.js ↔ Yjs binding                        │
│       │                                                                │
│       ├── Y.Doc (in-memory shared document)                             │
│       │      ├── y-indexeddb ──> IndexedDB (local durable cache)        │
│       │      ├── Y.UndoManager (local user undo/redo)                   │
│       │      └── Awareness (ephemeral cursors and presence)             │
│       │                                                                │
│       ├── HocuspocusProvider ── WebSocket ───────────────┐              │
│       │                                                  │              │
│       ├── REST client ── HTTPS / JSON ───────────────┐   │              │
│       │                                              │   │              │
│       └── WebRTC audio + Web Audio API                │   │              │
│                                                      │   │              │
└──────────────────────────────────────────────────────│───│──────────────┘
                                                       │   │
                    ┌──────────────────────────────────┘   │
                    ▼                                      ▼
          ┌─────────────────────┐              ┌────────────────────────┐
          │ API SERVER          │              │ HOCUSPOCUS SERVER      │
          │ Node.js + TypeScript│              │ WebSocket / Yjs sync   │
          │ Express             │              │                        │
          │                     │              │ - Authenticate access  │
          │ - Authentication    │              │ - Authorize board      │
          │ - Board management  │              │ - Load/save Y.Doc      │
          │ - Membership/access │              │ - Broadcast updates    │
          │ - Revision metadata │              │ - Awareness relay      │
          └──────────┬──────────┘              └───────────┬────────────┘
                     │                                     │
                     └──────────────────┬──────────────────┘
                                        ▼
                              ┌────────────────────┐
                              │ PostgreSQL         │
                              │                    │
                              │ - Users             │
                              │ - Boards            │
                              │ - Memberships       │
                              │ - Yjs updates       │
                              │ - Snapshots         │
                              │ - Revision metadata │
                              └────────────────────┘

          OPTIONAL / LATER: SPATIAL AUDIO INFRASTRUCTURE

          Browser A  <──── WebRTC audio ────>  Browser B
                  \                            /
                   \──── SFU (e.g. LiveKit) ──/
                         if required by scale

          WebRTC signaling is handled by a dedicated signaling
          flow in the backend; it is not document synchronization.
```

**Initial deployment:** Use a modular backend codebase with an API
server and a Hocuspocus collaboration server. They may run as separate
processes for operational clarity, but do not introduce microservices,
Redis, or an SFU until a measured requirement justifies them.

## 2. Main Architectural Components

### 2.1 Client Application

**Technologies:** React, TypeScript, Vite, Fabric.js, Yjs.

Responsibilities:

-   Render the application interface and canvas.
-   Handle pointer, keyboard, selection, and tool interactions.
-   Maintain the active local `Y.Doc`.
-   Convert Fabric.js interactions into Yjs document transactions.
-   Render remote Yjs changes into Fabric.js.
-   Manage local undo/redo.
-   Maintain local persistence through IndexedDB.
-   Display remote cursors and participant presence.
-   Manage audio playback and spatial attenuation when that phase is
    implemented.

Fabric.js is the canvas rendering and interaction engine. It is not the
source of truth for collaborative document data. The Yjs document is the
source of truth for durable shared canvas elements once collaboration is
introduced.

A custom Fabric.js--Yjs binding is required. Avoid allowing Fabric.js
events and Yjs observers to continuously trigger each other; use
transaction origins and explicit update paths to prevent feedback loops.

### 2.2 Local Document State

Each board has a corresponding Yjs `Y.Doc`.

Conceptual document structure:

``` text
Y.Doc
 ├── Y.Map("elements")
 │    ├── elementId → element data
 │    ├── elementId → element data
 │    └── ...
 ├── Y.Map("documentMetadata")
 └── other collaborative structures when required
```

An element may contain:

-   Stable element ID.
-   Element type.
-   Position and dimensions.
-   Rotation.
-   Fill, stroke, and other style properties.
-   Text or freehand path data.
-   Relevant application metadata.

Use `Y.Text` for text that needs character-level concurrent editing. Do
not assume that storing an entire text string in an ordinary map field
provides character-level merge behavior.

The exact Yjs structures should be finalized with the document schema
before implementing the binding.

### 2.3 Local Persistence

**Technology:** `y-indexeddb` with browser IndexedDB.

Responsibilities:

-   Persist Yjs updates locally.
-   Restore the local document after refresh.
-   Retain offline modifications.
-   Allow a previously loaded board to remain editable without
    connectivity.

IndexedDB is a local recovery mechanism. It does not replace durable
server-side persistence or server backups.

The UI should distinguish between: - Saved locally. - Synchronizing. -
Synchronized with the server. - Offline / waiting to reconnect. -
Synchronization error.

Do not claim that an edit is server-persisted merely because it has been
written to IndexedDB.

### 2.4 Collaboration Server

**Technology:** Hocuspocus over WebSockets.

Responsibilities:

-   Maintain collaboration sessions for board documents.
-   Authenticate incoming connections.
-   Authorize users for the requested board.
-   Exchange Yjs document updates.
-   Relay Yjs Awareness information.
-   Load and persist document state through an application-owned
    persistence adapter.

Use a stable board ID as the collaboration document name. The server
must verify board membership before allowing access.

Hocuspocus handles the Yjs collaboration protocol. The application
remains responsible for authorization, durable storage policy,
retention, and recovery behavior.

### 2.5 REST API Server

**Technology:** Node.js, TypeScript, Express.

Responsibilities:

-   User authentication and session management.
-   Create, list, rename, and delete boards.
-   Manage board membership and permissions.
-   Return board metadata.
-   Create and list revision metadata.
-   Initiate and authorize operations that are not document-update
    messages.

REST is not the transport for individual canvas edits. Collaborative
document updates travel through the Yjs WebSocket connection.

### 2.6 Database and Server Persistence

**Technology:** PostgreSQL.

Store relational application data such as:

-   Users.
-   Boards.
-   Board memberships and permissions.
-   Revision and snapshot metadata.
-   Durable Yjs document updates and/or snapshots.

Canvas elements should generally remain inside the Yjs document rather
than being represented as one relational database row per canvas object.

Implement an application-owned document persistence repository/adapter
for loading and storing Yjs state. Use incremental updates and periodic
snapshots/checkpoints where practical. Avoid rewriting the entire
document after every pointer movement.

A practical persistence strategy is:

1.  Load the latest snapshot for a board.
2.  Apply updates recorded after that snapshot.
3.  Serve the reconstructed Yjs document to the collaboration session.
4.  Persist incoming updates durably.
5.  Periodically create a new snapshot/checkpoint.
6.  Retain or compact older updates according to a tested recovery
    policy.

Define exactly when the server acknowledges an update as durably
persisted. A WebSocket message being delivered to another client is not,
by itself, proof of database durability.

### 2.7 Presence and Awareness

**Technology:** Yjs Awareness.

Presence is ephemeral information, not durable canvas content.

Examples:

-   Cursor position.
-   User display name and avatar reference.
-   Current viewport or avatar position.
-   Selected tool or activity indicator.
-   Voice participation and mute status, where appropriate.

Awareness updates should be throttled or coalesced to avoid broadcasting
every raw pointer event. Presence should not be written to the document
update log or permanent document snapshots.

Initially, use the Awareness propagation provided by the collaboration
server. Add Redis Pub/Sub only if multiple collaboration-server
instances need cross-instance message propagation and the chosen
deployment requires it. Redis is not required for a single-instance
prototype.

### 2.8 Spatial Audio

**Technologies:** WebRTC, Web Audio API. An SFU such as LiveKit is a
later infrastructure option, not an initial dependency.

Responsibilities:

-   Request microphone permission only after explicit user action.
-   Join and leave a board's voice session.
-   Exchange WebRTC connection information through a signaling channel.
-   Establish audio connections.
-   Associate each participant with a position in the shared workspace.
-   Apply local distance-based audio attenuation.
-   Clean up media tracks and peer connections when participants leave.

Keep audio independent from the canvas document. A user must be able to
use the whiteboard even if microphone access or voice infrastructure is
unavailable.

For an initial small-room implementation, evaluate peer-to-peer WebRTC.
A full mesh has increasing connection and upload costs as participant
count grows. Introduce an SFU when room size, network behavior, or
reliability requirements justify it.

WebRTC signaling is separate from Yjs document synchronization. It may
use backend infrastructure already operated by the project, but should
have its own message types, authorization checks, and lifecycle.

## 3. Core Data Flows

### 3.1 Phase 1 --- Local Canvas Editing

Before networking is introduced:

1.  The user creates or opens a board.
2.  The client loads the board's local document representation.
3.  The user creates or moves an element in Fabric.js.
4.  The application updates its local document model immediately.
5.  The canvas renders the result without waiting for a server.
6.  The document is persisted locally.
7.  Refreshing or reopening the board restores its saved state.

**Phase 1 objective:** Establish reliable canvas interactions and local
persistence without depending on authentication, WebSockets, PostgreSQL,
or Yjs networking.

The implementation should keep the document and canvas boundaries ready
for the later Yjs integration rather than coupling business logic
directly to Fabric.js objects.

### 3.2 Local-First Edit and Offline Synchronization (Phase 2)

After Yjs and collaboration are integrated:

1.  The user drags a rectangle on the canvas.
2.  The custom Fabric.js--Yjs binding translates the interaction into a
    transaction on the local `Y.Doc`.
3.  The local canvas reflects the change immediately; no server round
    trip is required for local responsiveness.
4.  `y-indexeddb` persists the Yjs update locally in IndexedDB.
5.  `HocuspocusProvider` sends the Yjs update over the WebSocket
    connection when online.
6.  Hocuspocus distributes the update to other authorized clients and
    invokes the configured persistence path.
7.  Other clients apply the update to their Yjs documents and update
    their canvas renderings.

**When offline:**

1.  Local edits continue to update the local Yjs document.
2.  `y-indexeddb` retains those updates.
3.  The client reconnects when connectivity returns.
4.  Yjs synchronization exchanges document state information and missing
    updates.
5.  Concurrent updates are merged according to Yjs CRDT semantics.
6.  The resulting document state converges across clients, assuming
    updates are retained and eventually exchanged.

Do not describe this as "zero conflicts" in every user-experience sense.
Yjs provides conflict-free convergence of its replicated data
structures, but simultaneous edits to the same logical object can still
require product-level policies. For example, two users dragging the same
rectangle may produce a convergent result that is not necessarily the
interaction either user expected.

Define and test policies for same-element movement, deletion versus
modification, and concurrent property edits.

### 3.3 Presence and Cursor Synchronization

1.  A client updates its local Awareness state when the cursor or
    viewport changes.
2.  The Awareness update is throttled/coalesced.
3.  The collaboration connection relays the ephemeral update to other
    clients in the document session.
4.  Other clients render the remote cursor, name, avatar, or viewport
    indicator.
5.  Presence disappears when the client disconnects or its Awareness
    state is removed/expired.

Awareness is not part of the durable Yjs document and should not be
stored in PostgreSQL as document history.

### 3.4 Proximity Audio Engine (Phase 3)

Each participant publishes an agreed spatial position through ephemeral
presence. Prefer a clearly defined avatar/world position for proximity
calculations. A viewport center can be used only if that is the intended
product behavior; it is not automatically equivalent to where a person
is working.

For local participant position `(x1, y1)` and remote participant
position `(x2, y2)`, calculate Euclidean distance:

\[ d = `\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}`{=tex} \]

The client-side audio controller maps distance to a target gain:

-   If (d `\le `{=tex}R\_{`\text{inner}`{=tex}}): target volume is
    `1.0`.
-   If (R\_{`\text{inner}`{=tex}} \< d \< R\_{`\text{outer}`{=tex}}):
    target volume decreases smoothly from `1.0` to `0.0`.
-   If (d `\ge `{=tex}R\_{`\text{outer}`{=tex}}): target volume is
    `0.0`.

A simple linear attenuation is:

\[ g(d) =
```{=tex}
\begin{cases}
1, & d \le R_{\text{inner}} \\
\frac{R_{\text{outer}}-d}{R_{\text{outer}}-R_{\text{inner}}},
& R_{\text{inner}} < d < R_{\text{outer}} \\
0, & d \ge R_{\text{outer}}
\end{cases}
```
\]

Use Web Audio API `GainNode` to adjust each remote participant's audio.
Smooth gain changes with audio parameter automation to avoid abrupt
volume jumps. An optional `PannerNode` can provide stereo positioning if
that interaction is desired.

Important implementation notes:

-   Apply attenuation locally; do not send raw audio through the Yjs
    document channel.
-   A zero gain does not necessarily stop network transmission or save
    bandwidth. Do not claim bandwidth savings unless the media layer
    actually pauses, changes subscriptions, or otherwise stops receiving
    the stream.
-   Keep mute state, microphone permission, and voice-session membership
    explicit.
-   Handle participants joining, leaving, reconnecting, and changing
    position.
-   Test coordinate scaling so canvas zoom does not unexpectedly change
    perceived audio distance.

### 3.5 Undo / Redo Strategy

Use `Y.UndoManager` for collaborative document undo/redo after Yjs
integration.

-   Track only transactions created by the local user's application
    origin(s).
-   Use explicit transaction origins when applying local user actions.
-   Do not track remote transactions as local undo operations.
-   Configure tracked origins deliberately; do not rely on an assumed
    default origin.
-   Group related changes into meaningful undo units using capture
    boundaries or an appropriate capture timeout.
-   Test undo/redo for creation, deletion, movement, text edits, and
    concurrent remote changes.

This provides per-client undo behavior for that client's tracked
changes. It does not automatically implement durable version history,
named snapshots, branching, or visual diffs. Those are separate Phase 4
capabilities.

### 3.6 Version History and Snapshots (Phase 4)

1.  The server creates a durable checkpoint/snapshot for a board.
2.  PostgreSQL stores the snapshot data and revision metadata.
3.  Revision metadata identifies the board, parent revision (if
    applicable), creator, timestamp, and optional name.
4.  The user can inspect available revisions.
5.  Restoring a revision creates a controlled document restoration
    operation or a new revision based on the selected snapshot.
6.  Branching, if implemented, records parent-revision relationships
    without silently overwriting the active document.

Keep ordinary local undo/redo separate from durable revision history.
Define snapshot retention and compaction so storage remains manageable.

## 4. Data Ownership and Persistence Rules

  -----------------------------------------------------------------------
  Data                    Primary location        Durable?
  ----------------------- ----------------------- -----------------------
  Active canvas document  Client `Y.Doc`          In memory; locally
                                                  persisted

  Local offline updates   IndexedDB via           Yes, subject to browser
                          `y-indexeddb`           storage limits

  Shared document updates Hocuspocus/Yjs session  In transit / active
                                                  session

  Server document state   PostgreSQL snapshots    Yes, subject to backup
                          and updates             and retention policy

  Board metadata          PostgreSQL              Yes

  User and membership     PostgreSQL              Yes
  data                                            

  Cursor and viewport     Yjs Awareness           No
  presence                                        

  Audio streams           WebRTC media            No
                          connections             

  Audio gain calculations Client Web Audio API    No

  Revision metadata       PostgreSQL              Yes

  Revision snapshots      PostgreSQL              Yes, subject to
                                                  retention policy
  -----------------------------------------------------------------------

## 5. Deployment and Scaling Strategy

### Initial implementation

-   Start with one API server deployment.
-   Start with one Hocuspocus collaboration server deployment.
-   Use one PostgreSQL database.
-   Use browser IndexedDB for local persistence.
-   Do not add Redis or an SFU without a demonstrated need.
-   Keep backend modules separated even if they share one repository.

### Later scaling options

Introduce additional infrastructure only when load tests or deployment
requirements justify it:

-   **Redis:** Cross-instance pub/sub or shared ephemeral coordination
    when multiple collaboration nodes require it. Confirm the Hocuspocus
    scaling design and adapter support before adopting it.
-   **SFU (e.g. LiveKit):** More efficient multi-party audio routing
    than a large peer-to-peer mesh.
-   **Multiple collaboration nodes:** Requires room-aware routing and a
    supported shared persistence/coordination design. A Redis pub/sub
    adapter alone does not automatically make independent Yjs document
    instances consistent.
-   **Storage optimization:** Snapshot compaction, update retention,
    database indexing, and backup/restore testing.

## 6. Reliability and Performance Requirements

-   Local canvas interactions must not wait for network acknowledgment.
-   Do not transmit the complete canvas document for every edit.
-   Batch or coalesce high-frequency pointer and freehand updates
    appropriately.
-   Throttle presence updates; cursor movement does not need to be
    persisted.
-   Avoid unnecessary React re-renders and full-canvas redraws.
-   Use viewport culling or other rendering optimizations when
    measurements justify them.
-   Reconnect with bounded retry/backoff behavior.
-   Validate document access, message sizes, and update rates on the
    server.
-   Test browser refresh, offline editing, reconnect, duplicate/delayed
    updates, server restart, and database failure.
-   Distinguish local persistence from server durability in both
    implementation and UI.
-   Measure local action-to-render latency separately from network
    propagation latency. Do not promise sub-50 ms end-to-end latency
    across arbitrary internet connections.

## 7. Development Phases and Architecture Boundaries

### Phase 0 --- Architecture and Contracts

-   Finalize requirements and architecture.
-   Define the canvas document schema.
-   Define Fabric.js--document binding responsibilities.
-   Define REST and collaboration authorization contracts.
-   Define persistence and revision models.
-   Establish repository structure and testing strategy.

### Phase 1 --- Core Local-First Canvas

-   React + TypeScript + Fabric.js.
-   Pan, zoom, shapes, text, selection, and manipulation.
-   Local undo/redo.
-   Board creation and restoration.
-   Local persistence.
-   No required WebSocket, PostgreSQL, Redis, or WebRTC dependency.

### Phase 2 --- Sync and Persistence

-   Authentication and board permissions.
-   Yjs document integration.
-   Custom Fabric.js--Yjs binding.
-   Hocuspocus WebSocket synchronization.
-   IndexedDB offline persistence through `y-indexeddb`.
-   PostgreSQL metadata and durable Yjs persistence.
-   Awareness-based cursors and presence.
-   Multi-client and offline/reconnect tests.

### Phase 3 --- Spatial Voice

-   WebRTC audio sessions.
-   Signaling and connection lifecycle.
-   Participant spatial positions.
-   Web Audio API distance attenuation.
-   Small-room peer-to-peer implementation or SFU if justified.
-   Audio permission, mute, reconnect, and cleanup tests.

### Phase 4 --- Versioning and Polish

-   Named snapshots.
-   Revision metadata and history UI.
-   Restore previous versions.
-   Branching and comparison where feasible.
-   Performance optimization.
-   Security, reliability, deployment, and recovery testing.

## 8. Key Engineering Decisions

1.  Fabric.js is responsible for canvas interaction and rendering; it is
    not the durable collaborative source of truth.
2.  Yjs is responsible for replicated document state and merging
    concurrent updates.
3.  `y-indexeddb` provides browser-local persistence and offline
    recovery.
4.  Hocuspocus transports Yjs document updates and Awareness over
    WebSockets.
5.  PostgreSQL stores application metadata and durable document
    persistence through an application-owned adapter.
6.  REST APIs manage authentication, boards, membership, permissions,
    and revision metadata; they do not carry ordinary canvas edits.
7.  Awareness carries ephemeral presence and is not written to durable
    document history.
8.  WebRTC carries audio media; Web Audio API applies local spatial
    attenuation.
9.  WebRTC signaling is distinct from Yjs document synchronization.
10. Redis and an SFU are optional scaling choices, not prerequisites for
    the initial product.
11. Local undo/redo and durable version history are separate features.
12. Build and test each phase before introducing the next major
    subsystem.
