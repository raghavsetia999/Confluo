# Confluo --- Architecture & Product Decisions

**Status:** Baseline decisions for implementation\
**Team:** Small\
**Target development window:** 3--4 months\
**Primary goal:** Engineering depth and a reliable end-to-end
collaborative product\
**Canvas engine:** Fabric.js\
**Frontend:** React + TypeScript + Vite

This document records the decisions the team should build against. It is
deliberately not a list of every possible technology. Decisions are
split into:

-   **Decided:** the implementation baseline.
-   **Deferred:** intentionally postponed until there is evidence or a
    milestone requires it.
-   **Open validation:** a specific question that must be answered by a
    prototype or test before production hardening.

If a decision changes, update this file with the reason, date, and
consequences. Do not silently introduce a second architecture.

------------------------------------------------------------------------

## 1. Product decisions

### D-001 --- Product definition

**Decision: Confluo is a real-time collaborative infinite canvas with
proximity-based voice communication.**

The primary shared object is a board. People can create and edit visual
elements on that board while seeing collaborators' changes and presence.
Voice is tied to the collaborative room and uses participants'
canvas-space positions to influence local audio volume.

The product is not initially a general-purpose video-conferencing
platform, a full project-management suite, or a diagramming tool with
every possible shape and integration.

**Reason:** A narrow, coherent product is achievable by a small
team and allows the engineering work to focus on collaborative state,
synchronization, and spatial interaction.

### D-002 --- Delivery strategy

**Decision: Build a complete vertical slice before adding advanced
features.**

The project should progress in this order:

1.  A user can create and reopen a board.
2.  A second browser can join and collaborate.
3.  Offline edits survive and converge after reconnect.
4.  Presence is visible.
5.  Proximity voice works in a small room.
6.  Named versions and restoration are added.
7.  Reliability, performance, security, and deployment are hardened.

**Reason:** Each milestone proves a real system capability. Avoid
building isolated infrastructure that is not yet used by the product.

### D-003 --- Initial supported room size

**Decision: Optimize the first release for small team rooms, not
hundreds of simultaneous participants.**

Design interfaces so a larger deployment is possible, but do not
prematurely introduce distributed infrastructure. Measure actual board
size, update rate, participant count, and audio behavior before scaling.

**Reason:** A small team has limited time. Correctness and
recoverability matter more than speculative scale.

------------------------------------------------------------------------

## 2. Client and canvas decisions

### D-004 --- Frontend stack

`<badge color="success">`{=html}Decided`</badge>`{=html}

**Decision:** React + TypeScript + Vite.

Use TypeScript for document models, API contracts, collaboration
messages, and canvas adapters. Keep UI state separate from shared board
state.

**Reason:** This stack is familiar, quick to iterate on, and provides
useful type boundaries for a system with several interacting subsystems.

### D-005 --- Canvas engine

`<badge color="success">`{=html}Decided`</badge>`{=html}

**Decision:** Use Fabric.js for the first implementation.

Fabric.js is responsible for rendering, hit testing, selection, and
pointer-driven editing. It is not the canonical persisted data model.

**Reason:** The team selected Fabric.js to keep the canvas
implementation feasible within the project timeline.

**Constraint:** Put Fabric-specific behavior behind a canvas
adapter/controller. Shared document logic must not depend on Fabric
object instances or internal Fabric fields.

### D-006 --- Shared document model

`<badge color="success">`{=html}Decided`</badge>`{=html}

**Decision:** Use Yjs as the canonical shared board model from the
beginning, including the local-only canvas milestone.

The client owns a local `Y.Doc` even when no collaboration server is
connected. Fabric.js renders a projection of that document. User actions
update the document through a defined command/adapter layer.

**Reason:** Yjs is already the selected collaboration model. Starting
with a separate custom local model and migrating later creates avoidable
conversion, testing, and conflict risks.

**Implementation shape:**

``` text
React UI
   │
   ▼
Canvas commands / document adapter
   │
   ▼
Y.Doc  ◄──── y-indexeddb ────► IndexedDB
   │
   ▼
Fabric.js projection
```

The exact direction of rendering and optimistic updates may be refined,
but there must be one canonical shared document state.

### D-007 --- Board document structure

**Decision:** Use stable element IDs and a structured Yjs document.

Recommended starting shape:

``` text
Y.Doc
├── meta: Y.Map
└── elements: Y.Map<elementId, element>
    ├── elementId → Y.Map of properties
    └── text content → Y.Text where concurrent text editing is needed
```

Use a separate Y.Map for each element's independently editable
properties rather than replacing a whole serialized object for every
small change.

**Reason:** Property-level structure gives the team a clearer basis for
concurrent edits and reduces accidental overwrites of unrelated fields.

**Constraints:**

-   Every element has a stable ID.
-   Element types and properties are validated at the document boundary.
-   Fabric runtime objects, DOM nodes, event handlers, and rendering
    caches are never stored in Yjs.
-   Freehand points are stored as document data, but pointer samples
    should be batched into sensible stroke updates rather than
    transmitted as one network update per raw pointer event.
-   Use `Y.Text` for text content if character-level concurrent editing
    is part of the supported text behavior. Do not assume a normal
    string automatically provides character-level merging.

### D-008 --- Local persistence

`<badge color="success">`{=html}Decided`</badge>`{=html}

**Decision:** Use IndexedDB through `y-indexeddb` for local Y.Doc
persistence.

Do not create a parallel custom offline operation log in the first
version.

**Reason:** This uses the Yjs ecosystem directly and lets the same
document model work online and offline.

**Constraints:**

-   Test browser refresh, tab close, browser restart, and reconnect.
-   Treat local data as a cache and offline working copy, not proof of
    server authorization.
-   Include document schema versioning and a deliberate migration
    strategy.
-   Explain in the UI when changes are local but not yet synchronized.

### D-009 --- Local UI state vs shared state

**Decision:** Keep tool selection, open dialogs, hover state, local drag
previews, audio output volume, and similar UI details local to the
browser.

Share only information that collaborators need, such as document edits
and selected presence information.

**Reason:** Sharing every UI detail creates unnecessary network traffic
and surprising cross-user behavior.

### D-010 --- Viewport behavior

**Decision:** Treat viewport position and zoom as per-user state by
default. Publish viewport information through Awareness only when needed
for live collaboration features.

Do not persist a single global board viewport that forces every
collaborator to see the same pan and zoom.

**Reason:** Each participant should be free to inspect a different part
of an infinite canvas. A future "follow presenter" feature can be
explicit and opt-in.

------------------------------------------------------------------------

## 3. Collaboration and synchronization decisions

### D-011 --- Collaboration protocol

`<badge color="success">`{=html}Decided`</badge>`{=html}

**Decision:** Use Yjs updates over WebSocket, with Hocuspocus as the
initial collaboration server.

**Reason:** This keeps document synchronization based on Yjs rather than
creating a custom operational transformation or synchronization
protocol.

**Constraints:**

-   Authenticate the WebSocket connection.
-   Authorize access to the requested board.
-   Validate room/document identifiers.
-   Use secure WebSockets (`wss://`) in production.
-   Keep application-specific authorization and persistence decisions
    explicit; do not assume a WebSocket connection alone grants access.

### D-012 --- Presence transport

**Decision:** Use Yjs Awareness for ephemeral presence such as cursor,
display identity, selection, and optional viewport information.

Presence is not part of the durable board document and is not stored in
PostgreSQL by default.

**Reason:** Presence changes frequently and only matters while
participants are connected.

**Constraints:**

-   Server-derived identity and permissions are authoritative.
-   Do not trust a client-supplied display name or role as proof of
    identity.
-   Throttle or coalesce high-frequency cursor and viewport updates.
-   Handle stale presence and disconnect cleanup.

### D-013 --- Conflict behavior

**Decision:** Rely on Yjs for convergence of shared replicated
structures, but define product-level semantics for operations on the
same logical element.

Examples requiring explicit tests:

-   Two users change different properties of one rectangle.
-   Two users change the same property.
-   One user deletes an element while another edits it.
-   Two users edit the same text.
-   A user goes offline, edits, and reconnects after another user has
    edited the board.

**Reason:** CRDT convergence means replicas can reach a consistent
state; it does not guarantee that every resulting interaction matches
the product's intended UX.

**Initial policy:** Prefer independent property updates where possible.
Treat deletion as a deliberate operation and test delete-vs-edit
behavior. Document any last-writer-wins behavior that remains.

### D-014 --- Undo and redo

**Decision:** Use Yjs `UndoManager` for local-user undo/redo, with
explicit transaction origins and tracked origins.

Do not implement global "undo the last action by anyone" behavior in the
first release.

**Reason:** A user's undo should not casually reverse another
collaborator's work.

**Constraints:**

-   Define which local commands are undoable.
-   Exclude remote transactions from the local undo stack.
-   Test undo after a remote edit to the same element.
-   Treat named versions and restore as a separate feature.

### D-015 --- Network acknowledgement states

**Decision:** Distinguish these states in code and, where useful, in the
UI:

1.  **Locally saved:** present in the local Y.Doc and persisted to
    IndexedDB.
2.  **Server received/applied:** received and applied by the
    collaboration service.
3.  **Durably persisted:** committed by the server persistence layer.
4.  **Peer applied:** another connected client has applied the update.

Do not label an edit "saved" merely because a WebSocket send call
returned.

**Reason:** Local persistence, transport delivery, database durability,
and peer convergence are different events.

**Open validation:** Confirm exactly what the selected Hocuspocus
persistence adapter acknowledges and how the application can detect
durable persistence. If the adapter does not expose the needed signal,
add an explicit persistence status mechanism.

------------------------------------------------------------------------

## 4. Backend and durable storage decisions

### D-016 --- Backend API

`<badge color="success">`{=html}Decided`</badge>`{=html}

**Decision:** Use a Node.js + TypeScript REST API for account, board
metadata, membership, permissions, and version operations.

Express or Fastify may be selected during repository setup; the team
should choose one and keep the API contract independent of the
framework.

**Reason:** These operations are request/response business operations
and should not be mixed into the Yjs document synchronization protocol.

### D-017 --- Primary database

`<badge color="success">`{=html}Decided`</badge>`{=html}

**Decision:** Use PostgreSQL for durable application data.

Initial logical entities:

-   Users or external identity references.
-   Boards.
-   Board memberships and roles.
-   Yjs document persistence.
-   Snapshots/checkpoints.
-   Named board versions.
-   Optional asset metadata if file uploads enter scope.

**Reason:** PostgreSQL provides transactional durability and supports
the relational access-control and metadata model.

### D-018 --- Yjs server persistence

**Decision:** Use a documented, supported Yjs/Hocuspocus persistence
adapter backed by PostgreSQL. Persist document updates and create
recoverable snapshots/checkpoints.

Do not write the entire board JSON to the database on every pointer
movement.

**Reason:** Yjs updates are the natural persistence unit for a
collaborative document. Snapshots limit the work required to reconstruct
a document as the update log grows.

**Open validation before committing the schema:**

-   Select the exact adapter and version.
-   Verify its update persistence and acknowledgement behavior.
-   Verify recovery after a process crash or restart.
-   Define snapshot creation and update compaction.
-   Test recovery from a snapshot plus subsequent updates.

Do not invent a custom persistence format before evaluating the
adapter's supported model.

### D-019 --- Snapshot and compaction safety

**Decision:** Keep update history until a verified snapshot covers it
and can successfully reconstruct the document.

Compaction is allowed only after the snapshot is durable and
recovery-tested.

**Reason:** Deleting updates too early can permanently lose board state.

**Constraint:** A user-visible named version must remain addressable
independently of routine compaction.

### D-020 --- Redis

`<badge color="warning">`{=html}Deferred`</badge>`{=html}

**Decision:** Do not add Redis to the first single-instance deployment.

Introduce Redis only when there is a concrete need for cross-instance
coordination, pub/sub, or another measured requirement.

**Reason:** Redis adds deployment and operational complexity. It does
not automatically make independent in-memory Yjs documents consistent or
replace durable persistence.

**Future requirement:** If multiple collaboration instances are
introduced, explicitly design document routing, cross-instance update
propagation, and persistence ownership. Redis may be one component of
that design, not the whole solution.

### D-021 --- File and image assets

`<badge color="warning">`{=html}Deferred`</badge>`{=html}

**Decision:** Keep arbitrary image/file uploads out of the first core
canvas milestone unless the product requirements make them essential.

If added, store file bytes in object storage and store
references/metadata in PostgreSQL. Do not put large binary files inside
the Yjs document.

**Reason:** Asset upload, access control, cleanup, and export introduce
a separate subsystem.

------------------------------------------------------------------------

## 5. Voice and spatial audio decisions

### D-022 --- Voice transport

**Decision:** Use WebRTC for live voice media. Keep media transport
separate from Yjs document synchronization.

**Reason:** Canvas state and audio have different latency, bandwidth,
and lifecycle requirements.

### D-023 --- Signaling

**Decision:** Implement or adopt a dedicated WebRTC signaling path for
exchanging connection setup information. It may share deployment
infrastructure with the collaboration service, but it must remain a
separate logical responsibility.

Do not send audio packets through Hocuspocus or store them in
PostgreSQL.

**Reason:** Signaling establishes connections; it is not the media
transport itself.

### D-024 --- Initial audio topology

`<badge color="warning">`{=html}Deferred with a default`</badge>`{=html}

**Decision:** Prototype peer-to-peer WebRTC for small rooms first. Do
not build a custom SFU.

If room size or connection reliability makes peer-to-peer impractical,
integrate a managed or established SFU such as LiveKit rather than
implementing media routing from scratch.

**Reason:** A custom SFU is far beyond the useful scope of a two-person,
3--4 month project.

**Open validation:** Test the expected room size, browser support, NAT
traversal, TURN requirements, and connection behavior on real networks.
Peer-to-peer mesh cost grows with participant count.

### D-025 --- Proximity calculation

**Decision:** Use each participant's canvas-space position to calculate
distance and adjust the receiving client's audio gain locally with the
Web Audio API.

For positions A and B:

\[ d = `\sqrt{(x_A-x_B)^2 + (y_A-y_B)^2}`{=tex} \]

Use a configurable inner radius and outer radius:

-   Inside the inner radius: full volume.
-   Between the radii: gradual attenuation.
-   Outside the outer radius: muted or near-zero gain.

**Reason:** Audio attenuation is a local presentation decision. It
should not require database writes or server-side audio processing.

**Constraints:**

-   Define whether the relevant position is cursor, avatar, or an
    explicit user-controlled presence point.
-   Handle missing/stale position data.
-   Mute and microphone permissions must work independently of
    proximity.
-   Gain set to zero does not necessarily stop media packets; bandwidth
    optimization is a separate concern.

### D-026 --- Audio recording

`<badge color="warning">`{=html}Deferred`</badge>`{=html}

**Decision:** Do not record voice in the initial product.

**Reason:** Recording introduces consent, privacy, storage, retention,
and access-control obligations that are not needed to prove proximity
voice.

------------------------------------------------------------------------

## 6. Version history and recovery decisions

### D-027 --- Local undo vs named versions

**Decision:** Keep local undo/redo and named board versions as separate
features.

-   Undo/redo: recent local editing actions.
-   Named version: an explicit durable snapshot that can be inspected or
    restored.

**Reason:** They solve different user problems and have different
storage and permission requirements.

### D-028 --- Named versions

**Decision:** Implement named versions after core collaboration and
reconnect behavior are reliable.

A named version references a durable Yjs snapshot and metadata such as
creator, name, and creation time.

**Reason:** Version history is valuable, but it should be built on top
of a proven persistence and recovery layer.

### D-029 --- Restore semantics

**Decision:** A restore must be an explicit, permission-checked
operation. The first implementation should preserve the pre-restore
state as a recoverable version before changing the current board.

**Open validation:** Decide whether restore replaces the current
document contents or creates a new branch. Do not promise branching
history until its data model and UX are designed.

------------------------------------------------------------------------

## 7. Security and account decisions

### D-030 --- Authorization authority

**Decision:** The backend is authoritative for identity, board
ownership, membership, and roles.

Both REST operations and collaboration connections must enforce
authorization. Client-side checks are only for user experience.

**Reason:** A user must not gain access by editing local state or
forging an Awareness payload.

### D-031 --- Authentication implementation

**Decision:** Choose a conventional, well-maintained authentication
approach during Phase 0/early implementation. Prefer a managed identity
provider or a standard server-side session design over inventing a
custom token system.

If using browser cookies, configure `HttpOnly`, `Secure`, and an
appropriate `SameSite` policy. Never store plaintext passwords or
long-lived secrets in browser storage.

**Open validation:** Select the actual provider/session library and
document how the REST API and Hocuspocus validate the same user
identity.

### D-032 --- Transport and input security

**Decision:** Production traffic uses HTTPS and WSS. Validate document
updates and API inputs at trust boundaries; enforce payload limits and
rate limits.

Do not log passwords, session tokens, raw audio, or full private board
content as routine operational logs.

------------------------------------------------------------------------

## 8. Deployment and scaling decisions

### D-033 --- Initial deployment shape

**Decision:** Start with the smallest deployment that can reliably run
the API, collaboration service, and PostgreSQL. They may share a
repository and deployment environment, but keep clear module boundaries.

Do not begin with Kubernetes, multiple collaboration nodes, Redis, or a
custom gateway.

**Reason:** Operational complexity should follow demonstrated need.

### D-034 --- Scaling triggers

Add infrastructure only when measurements or product requirements
justify it:

  -----------------------------------------------------------------------
  Component                           Add when
  ----------------------------------- -----------------------------------
  Redis / shared pub-sub              Multiple service instances need
                                      coordination or cross-instance
                                      message propagation

  SFU                                 Peer-to-peer voice no longer meets
                                      room-size or reliability needs

  Object storage                      Board assets need durable storage
                                      outside the database

  Multiple collaboration instances    Single-instance capacity or
                                      availability becomes a measured
                                      bottleneck

  Background workers                  Exports, compaction, or other jobs
                                      become too expensive for request
                                      paths
  -----------------------------------------------------------------------

**Important:** Scaling the collaboration service requires a deliberate
strategy for routing each board to a document owner or coordinating
concurrent instances. Adding a load balancer alone is not sufficient.

### D-035 --- Observability

**Decision:** Add basic structured logs, error reporting, and health
checks early. Add detailed metrics for document update latency,
persistence failures, reconnects, room size, and WebRTC connection
quality as the corresponding features are implemented.

**Reason:** Collaborative failures can look like ordinary UI bugs unless
the team can distinguish local state, network, server, and persistence
problems.

------------------------------------------------------------------------

## 9. Milestones and acceptance criteria

### Milestone A --- Local-first canvas

-   A board can be created and reopened.
-   Fabric renders the Yjs document.
-   Basic elements can be created, selected, moved, edited, duplicated,
    and deleted.
-   Undo/redo works for local edits.
-   IndexedDB persistence survives refresh and browser restart.
-   No network dependency is required for the local editing loop.

### Milestone B --- Two-client collaboration

-   A second browser can join the same board.
-   Both clients see shared document edits.
-   Board access is authenticated and authorized.
-   A collaboration service restart does not lose durably persisted
    changes.
-   Tests cover edits to separate elements and the same element.

### Milestone C --- Offline and reconnect

-   A client can disconnect and continue editing locally.
-   Offline edits survive refresh/restart where browser storage remains
    available.
-   Reconnect synchronizes changes and converges.
-   The UI distinguishes unsynchronized local changes from
    server-persisted state.
-   Delete-vs-edit and same-property conflicts have documented behavior.

### Milestone D --- Presence and spatial voice

-   Participants see live cursors or avatars.
-   Presence expires after disconnect.
-   Users can enable, mute, and disable voice.
-   Proximity attenuation follows canvas-space distance.
-   Voice media is not persisted as board data.
-   Network tests cover realistic browser and NAT conditions.

### Milestone E --- Versions and hardening

-   A user can create a named version.
-   Version snapshots survive server restart.
-   Restore is authorized and preserves a recoverable pre-restore state.
-   Snapshot compaction is tested for recovery safety.
-   Board deletion and retention behavior are implemented.
-   Basic monitoring and operational documentation exist.

------------------------------------------------------------------------

## 10. Decisions intentionally not made yet

These should not block the first local canvas milestone. Resolve them
when their feature is reached:

1.  Exact authentication provider and session library.
2.  Express vs Fastify for the REST API.
3.  Exact Hocuspocus persistence adapter and its durability semantics.
4.  Exact PostgreSQL Yjs update/snapshot schema after adapter
    evaluation.
5.  Whether freehand strokes need a specialized compact representation.
6.  Exact simultaneous delete/edit and same-property conflict UX.
7.  Exact audio inner/outer radii and attenuation curve.
8.  TURN provider and deployment configuration.
9.  Whether the first voice release uses direct peer-to-peer only or an
    SFU-backed service after prototype testing.
10. Whether restore replaces the current document or creates a branch.
11. Whether personal viewport preferences are persisted.
12. Whether uploaded images/files are included in the first release.

A deferred decision is not permission to implement an arbitrary
solution. When the milestone arrives, run a small prototype, record the
chosen option, and update this file.

------------------------------------------------------------------------

## 11. Architecture rules the team must not violate

1.  **Yjs is the canonical shared board model; Fabric.js is its
    rendering and interaction layer.**
2.  **Use a local Y.Doc and IndexedDB from the beginning.**
3.  **Do not persist Fabric runtime objects or DOM state.**
4.  **Keep transient UI state separate from shared document state.**
5.  **Keep account, board metadata, membership, and permissions in the
    backend.**
6.  **Use Hocuspocus/WebSocket for Yjs synchronization, not as a
    replacement for the REST API.**
7.  **Keep Awareness ephemeral; do not store cursor movement as durable
    board history.**
8.  **Keep WebRTC media separate from document synchronization and
    PostgreSQL.**
9.  **Do not add Redis or a custom SFU before a measured need.**
10. **Do not compact Yjs updates until a durable, tested snapshot covers
    them.**
11. **Do not confuse local undo with named version history.**
12. **Do not claim data is server-saved merely because it was sent over
    a WebSocket.**
13. **The server, not the browser, decides who can access or modify a
    board.**
14. **Every important recovery and conflict claim must have a test.**

------------------------------------------------------------------------

## 12. How to maintain this file

When a decision changes, add or update:

-   Decision ID.
-   Previous decision.
-   New decision.
-   Reason for the change.
-   Impact on code, data, migration, and deployment.
-   Date and person/team making the change.

Do not delete the history of a consequential decision without recording
why it changed.

**This document is the team's current decision baseline, not a claim
that every deferred implementation detail has already been proven.** The
first engineering task is to validate the highest-risk assumptions with
small prototypes---especially Yjs persistence/recovery, Fabric-to-Yjs
synchronization, and WebRTC connectivity---before building the complete
product around them.
