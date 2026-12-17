# Confluo --- Data Storage & Ownership Specification

**Status:** Initial engineering specification\
**Product:** Confluo --- real-time collaborative infinite canvas with
proximity-based voice\
**Client:** React + TypeScript + Fabric.js\
**Collaboration:** Yjs + Hocuspocus over WebSocket\
**Backend:** Node.js + TypeScript REST API\
**Database:** PostgreSQL\
**Local persistence:** IndexedDB\
**Audio:** WebRTC (with a signaling service; optional SFU such as
LiveKit later)

------------------------------------------------------------------------

## 1. Purpose

This document defines:

-   Which data is stored on each user's device.
-   Which data is sent to Confluo's servers.
-   Which server data is stored permanently in PostgreSQL.
-   Which data is temporary and should not be persisted.
-   When data is written, synchronized, compacted, or deleted.
-   Which system is authoritative for each category of data.

The central rule is:

> **The client keeps a fast local working copy; the collaboration
> service synchronizes shared document changes; the backend stores
> durable account, board, membership, and document data. Temporary
> presence and live audio are not part of the permanent board record.**

The exact database schema and Yjs persistence adapter can evolve, but
the ownership boundaries in this document should remain stable.

------------------------------------------------------------------------

## 2. Data categories at a glance

  --------------------------------------------------------------------------
  Data category     Client device     Server memory / live PostgreSQL
                                      service              
  ----------------- ----------------- -------------------- -----------------
  Canvas objects    Yes, active copy  Yjs document while   Yes, through Yjs
  (shapes, text,    and offline copy  room is active       updates and
  strokes, sticky                                          snapshots
  notes)                                                   

  Board metadata    Cached copy       Loaded when needed   Yes
  (title, owner,                                           
  settings)                                                

  User account and  Small cached      Authenticated        Yes
  profile           profile/session   request context      
                    data                                   

  Board membership  Cached permission Checked during       Yes
  and permissions   result; never     connection/actions   
                    authoritative                          

  Cursor and        Yes, local state  Relayed through Yjs  No, normally
  selection                           Awareness            
  presence                                                 

  User viewport /   Yes               Awareness while      No, unless later
  position for live                   connected            introduced as an
  collaboration                                            explicit saved
                                                           preference

  Voice audio       Microphone        WebRTC peer/SFU      No
                    capture and       media routing        
                    remote playback                        
                    buffers                                

  Undo/redo working Yes, local        Yjs transaction      Not as the
  state             history /         processing           ordinary undo
                    Y.UndoManager                          stack
                    state                                  

  Named versions /  Cached version    Created on request   Yes
  snapshots         list, optional                         
                    local preview                          

  Exported PNG/SVG  Generated locally Only if explicitly   Only if
                    or by an export   uploaded             explicitly stored
                    worker                                 as an asset

  Temporary         Browser memory or Temporary processing Only final stored
  upload/download   temporary cache                        asset/metadata,
  data                                                     if applicable
  --------------------------------------------------------------------------

**Important:** PostgreSQL should not receive every cursor movement,
mouse event, audio packet, or viewport animation frame. Those are
transient interaction data, not durable document edits.

------------------------------------------------------------------------

## 3. Client-side storage

The browser has several different kinds of state. Do not put everything
into one storage mechanism.

### 3.1 In-memory application state

Use React state and/or a small client-side state store for short-lived
UI state.

Examples:

-   Currently selected tool: select, pan, rectangle, text, freehand,
    etc.
-   Selected object IDs.
-   Open menus, dialogs, and side panels.
-   Current zoom level and viewport transform.
-   Dragging and resizing previews.
-   Temporary pointer coordinates.
-   Local connection status.
-   Audio controls: mute, output volume, audio enabled.
-   Current board UI state.

**Lifetime:** Until the page is refreshed or the application state is
reset, unless deliberately restored.

**Persistence:** Not written to PostgreSQL. Only persist a preference
locally if it is useful after reload.

### 3.2 IndexedDB --- durable local working copy

IndexedDB is the browser's main local persistence layer. It can hold
structured data and binary Yjs updates.

Recommended contents:

  -----------------------------------------------------------------------
  Stored item             Suggested               Why it is stored
                          representation          
  ----------------------- ----------------------- -----------------------
  Local Yjs document      Binary Yjs update data  Reopen the board
  state / updates                                 quickly and preserve
                                                  offline edits

  Board cache metadata    JSON record             Know which local
                                                  document belongs to
                                                  which board

  Pending synchronization Small metadata record,  Recover or inspect
  state                   if needed by the chosen local sync status
                          provider                

  Optional user           JSON record             Restore non-sensitive
  preferences                                     preferences

  Optional export draft   Blob, only if needed    Avoid regenerating a
                                                  large export
                                                  immediately
  -----------------------------------------------------------------------

For a Yjs-based implementation, use `y-indexeddb` to persist the local
`Y.Doc`. Avoid inventing a second custom offline operation log unless
there is a concrete need.

Example conceptual local record:

``` ts
type LocalBoardCache = {
  boardId: string;
  lastOpenedAt: number;
  schemaVersion: number;
};
```

The Yjs document itself is persisted by the Yjs IndexedDB integration;
this metadata record is illustrative and does not replace it.

**Do not store:**

-   Passwords.
-   Long-lived access or refresh tokens in ordinary
    IndexedDB/localStorage.
-   Other users' private account data beyond what the UI needs.
-   Microphone recordings or raw audio streams.
-   Every pointer movement as a permanent history item.

Use secure, `HttpOnly`, `Secure`, `SameSite` cookies for browser
authentication where the chosen auth design supports them. Keep secrets
out of frontend bundles and client-side persistent storage.

### 3.3 Fabric.js is a rendering layer, not the source of truth

Fabric.js objects represent what is drawn on screen. They should not be
treated as the canonical collaboration database.

Recommended ownership:

-   **Yjs document:** canonical shared board state.
-   **Fabric.js canvas:** visual projection of that state.
-   **React/UI state:** local interface state.
-   **IndexedDB:** local persistence of the Yjs document.

A Fabric object should have a stable application-level ID and a
serializable representation. Do not rely on Fabric's runtime object
instance, internal cache, event handlers, or canvas references as
persisted data.

Example conceptual element model:

``` ts
type BoardElement = {
  id: string;
  type: "rectangle" | "ellipse" | "text" | "freehand" | "sticky";
  x: number;
  y: number;
  width?: number;
  height?: number;
  rotation?: number;
  zIndex: number;
  style: {
    fill?: string;
    stroke?: string;
    strokeWidth?: number;
    opacity?: number;
  };
  content?: string;
  points?: Array<{ x: number; y: number }>;
  createdBy: string;
  createdAt: number;
  updatedBy: string;
  updatedAt: number;
};
```

This is an application-level example, not a requirement to store every
optional property on every element. Define and validate the actual
schema in code.

For collaborative text, consider storing text content in a `Y.Text`
structure rather than replacing one whole string on every keystroke.
This gives Yjs finer-grained concurrent text editing.

### 3.4 What is cached locally?

Cache only what helps the app load and work smoothly:

-   The active board's Yjs document.
-   Small board metadata needed to display the board.
-   The current user's basic display profile.
-   Recent board list, if desired.
-   Non-sensitive UI preferences.

A local cache is not proof of permission. The server must check access
whenever a user connects to a board or requests a protected operation.

------------------------------------------------------------------------

## 4. Shared board document: what is stored

The shared board is the central collaborative data object.

A practical logical structure inside a Yjs document could be:

``` text
Y.Doc
├── boardMeta: Y.Map
│   ├── schemaVersion
│   └── other shared document-level settings
└── elements: Y.Map<elementId, element data>
    ├── element-1
    ├── element-2
    └── element-3
```

Possible element fields include:

-   Stable element ID.
-   Element type.
-   Position and dimensions.
-   Rotation and layer/order information.
-   Fill, stroke, opacity, and other visual properties.
-   Text content or a nested collaborative text type.
-   Freehand points.
-   Creator and creation timestamp.
-   Last editor and last update timestamp, where useful.

### 4.1 Store semantic data, not rendering internals

Store:

-   Rectangle geometry and style.
-   Text content and text style.
-   Freehand point data.
-   Sticky-note content and appearance.
-   Relationships between elements, if the product introduces groups or
    connectors.

Do not store:

-   Fabric object instances.
-   Canvas DOM elements.
-   Event listeners.
-   Selection handles.
-   Temporary drag previews.
-   Browser-specific rendering caches.
-   Derived pixel data that can be recreated from the document.

### 4.2 Stable IDs and schema versioning

Every element must have a stable ID that remains the same across clients
and reconnects. Generate IDs on the client using a collision-resistant
method such as `crypto.randomUUID()`.

Keep a document schema version. When the data model changes, introduce a
deliberate migration or compatibility strategy. Do not silently
reinterpret old document fields.

------------------------------------------------------------------------

## 5. Server-side storage

Confluo has three distinct server-side responsibilities:

1.  **REST API:** accounts, boards, membership, permissions, and version
    metadata.
2.  **Hocuspocus collaboration service:** active Yjs documents,
    WebSocket connections, update exchange, and Awareness relay.
3.  **PostgreSQL:** durable records.

These responsibilities may initially run in one deployable application,
but their data ownership should remain separate.

### 5.1 PostgreSQL --- durable data

PostgreSQL stores information that must survive:

-   Browser refreshes and device changes.
-   User logout and login.
-   Collaboration server restarts.
-   A board being closed by all users.
-   Long periods when no one is connected.

Recommended logical tables:

  -----------------------------------------------------------------------
  Table                   Important fields        Purpose
                          (illustrative)          
  ----------------------- ----------------------- -----------------------
  `users`                 `id`, `email`,          Account identity
                          `display_name`,         
                          `password_hash` or      
                          external auth ID,       
                          timestamps              

  `boards`                `id`, `title`,          Board identity and
                          `owner_id`,             metadata
                          `created_at`,           
                          `updated_at`,           
                          `schema_version`        

  `board_members`         `board_id`, `user_id`,  Board access and roles
                          `role`, `joined_at`     

  `yjs_updates`           `id`, `board_id`,       Durable Yjs update log,
                          `update_bytes`,         if using an
                          `created_at`            append-style
                                                  persistence adapter

  `yjs_snapshots`         `id`, `board_id`,       Compacted document
                          `snapshot_bytes`,       checkpoints
                          `created_at`,           
                          `covered_through`       

  `board_versions`        `id`, `board_id`,       User-visible named
                          `created_by`, `name`,   versions
                          `snapshot_id`,          
                          `created_at`            

  `sessions` (optional)   session                 Server-managed session
                          identifier/hash, user   lifecycle
                          ID, expiry              

  `assets` (optional)     `id`, `board_id`,       Metadata for uploaded
                          `storage_key`,          images/files
                          `mime_type`,            
                          `size_bytes`,           
                          `created_by`            
  -----------------------------------------------------------------------

The table names and exact columns are a starting point. Finalize them
alongside the selected Hocuspocus persistence adapter and authentication
design.

### 5.2 How canvas data is persisted

Do not write the entire board JSON to PostgreSQL for every mouse
movement.

For a Yjs document, the normal persistence model is:

1.  A client makes a local edit.
2.  Yjs produces an update.
3.  The collaboration provider sends the update to the Hocuspocus
    service.
4.  The service applies the update to the active Y.Doc.
5.  The persistence adapter saves the update durably.
6.  The service relays the update to other connected clients.

Use the persistence adapter's documented transaction and durability
behavior. A successful WebSocket send is not, by itself, proof that
PostgreSQL has committed the update.

For production-grade reliability, define what acknowledgement means:

-   **Locally saved:** the edit is present in the browser's IndexedDB.
-   **Server received:** the collaboration service has received/applied
    the update.
-   **Durably saved:** the persistence layer has committed it.
-   **Peer synchronized:** another connected client has applied it.

These are different states. The UI may show a small connection/saving
indicator rather than treating them as one event.

### 5.3 Updates and snapshots

An append-style update log can grow indefinitely. Use
snapshots/checkpoints to control growth:

-   Persist incoming Yjs updates.
-   Periodically create a full document snapshot.
-   Record which updates are covered by that snapshot.
-   Retain the snapshot and only the later updates needed to reconstruct
    the current state.
-   Compact or delete older update rows only after verifying the
    snapshot is durable and recoverable.

The exact compaction algorithm depends on the persistence adapter. Do
not delete update history merely because a snapshot creation was
started; verify completion and recovery first.

### 5.4 Board metadata and permissions

The REST API and PostgreSQL are authoritative for:

-   Board title and owner.
-   Membership and role.
-   Whether a user can read or edit a board.
-   Board deletion/archive state.
-   Named versions and version metadata.

The collaboration service must authenticate the connection and authorize
access to the requested board. Hiding a button in the frontend is not
access control.

------------------------------------------------------------------------

## 6. Temporary data: presence, cursors, and voice

Some data is required for live collaboration but should not be stored as
permanent board content.

### 6.1 Yjs Awareness --- ephemeral presence

Use Yjs Awareness (or an equivalent transient presence channel) for
information such as:

-   User ID and display name for the current session.
-   Cursor position.
-   Current selection, if shared.
-   Viewport position and zoom, if needed for collaboration.
-   Temporary activity state.

Example conceptual awareness payload:

``` ts
type AwarenessState = {
  user: {
    id: string;
    displayName: string;
    color: string;
  };
  cursor?: { x: number; y: number };
  viewport?: {
    x: number;
    y: number;
    zoom: number;
  };
  selectedElementIds?: string[];
};
```

Awareness is temporary. It is relayed to connected participants and
removed when a client disconnects or its awareness state expires.

**Do not save every cursor or viewport update to PostgreSQL.** Throttle
or coalesce updates so high-frequency pointer movement does not flood
the network.

The user's display name and permissions should come from authenticated
server-side identity, not be trusted just because a client includes them
in an Awareness payload.

### 6.2 Voice data --- WebRTC media

Voice is a live media stream, not a board document property.

Client-side:

-   Microphone capture stream.
-   Remote audio playback stream.
-   Audio device selection and mute state.
-   Web Audio nodes used for volume attenuation and spatial positioning.

Network/service side:

-   Signaling messages needed to establish or maintain peer connections.
-   ICE candidate exchange and connection metadata.
-   Media packets routed peer-to-peer or through an SFU.

PostgreSQL:

-   No raw audio packets or recordings by default.
-   Optionally store durable room settings or moderation/audit metadata
    if the product later requires them, with an explicit privacy policy.

A signaling server helps peers discover and connect to one another; it
is not the same thing as the audio media path. For small rooms,
peer-to-peer connections may be sufficient. Introduce an SFU when room
size, network reliability, or bandwidth makes it necessary.

### 6.3 Proximity information

The client can publish its current canvas-space position through
Awareness. Participants can calculate distance and adjust local audio
gain.

For users A and B:

\[ d = `\sqrt{(x_A-x_B)^2 + (y_A-y_B)^2}`{=tex} \]

A simple attenuation policy can be:

-   Inside the inner radius: full volume.
-   Between inner and outer radius: gradually reduce volume.
-   Outside the outer radius: mute or set gain to zero.

The exact formula is a product decision. Apply gain locally using the
Web Audio API. Do not persist continuous distance calculations or gain
changes in PostgreSQL.

Setting gain to zero does not necessarily stop media packets from being
transmitted. If bandwidth optimization is needed, separately design
track subscription or connection management.

------------------------------------------------------------------------

## 7. When data is saved and synchronized

This section defines the intended lifecycle of an edit.

### 7.1 Creating or editing a canvas object

1.  The user creates or changes an object in the UI.
2.  The application updates the local Y.Doc immediately.
3.  The Fabric canvas is updated from the document state (or
    optimistically updated and reconciled with it).
4.  `y-indexeddb` persists the local document update.
5.  If online, the Yjs provider sends the update to Hocuspocus.
6.  Hocuspocus applies and persists the update.
7.  Hocuspocus relays it to other connected clients.
8.  Other clients apply the update to their local Y.Doc and render the
    resulting state.

The user should not have to wait for a round trip to the server before
seeing their own edit.

### 7.2 Offline editing and reconnecting

When offline:

-   Continue applying edits to the local Y.Doc.
-   Persist those edits in IndexedDB.
-   Show that the board is offline or not yet synchronized.
-   Do not claim that offline changes are server-saved.

When reconnected:

-   Re-establish the authenticated collaboration connection.
-   Load/synchronize the server document state.
-   Exchange pending local updates.
-   Let Yjs merge concurrent updates.
-   Confirm the resulting state is synchronized.

Yjs provides convergence for replicated shared data structures. It does
not automatically decide every product-level semantic conflict. For
example, simultaneous edits to the same logical object may converge to a
valid data state while still requiring a deliberate rule for which
property value should win.

### 7.3 Board title and membership changes

Board title, membership, and permissions are ordinary backend records:

1.  Client sends an authenticated HTTPS request.
2.  API validates the request and permission.
3.  API commits the change to PostgreSQL.
4.  API returns the committed result.
5.  Client updates its cache/UI.

These changes should not be placed in the canvas Y.Doc unless there is a
clear reason they must be collaboratively edited as document content.

### 7.4 Presence and cursor movement

-   Send ephemeral Awareness updates while connected.
-   Throttle/coalesce frequent position changes.
-   Relay to current room participants.
-   Remove or expire state on disconnect.
-   Do not write each update to PostgreSQL.

### 7.5 Named version creation

When a user explicitly creates a named version:

1.  Verify the user has permission.
2.  Capture a consistent Yjs document snapshot.
3.  Persist the snapshot durably.
4.  Create a `board_versions` metadata record referencing it.
5.  Return the created version to the client.

A named version is durable history. It is different from local
undo/redo.

------------------------------------------------------------------------

## 8. Undo, redo, and version history are different

  -----------------------------------------------------------------------
  Mechanism         Scope             Where it lives    Purpose
  ----------------- ----------------- ----------------- -----------------
  Local undo/redo   Current user's    Client memory,    Quickly reverse
                    local editing     using             the user's recent
                    actions           Y.UndoManager     edits

  Shared document   All               Y.Doc, IndexedDB, Current converged
  state             collaborators'    server            board
                    edits             persistence       

  Named version     Explicit saved    PostgreSQL        Restore or
                    point in time     snapshot +        inspect an
                                      version metadata  earlier board
                                                        state
  -----------------------------------------------------------------------

Use Y.UndoManager with carefully defined tracked transaction origins so
a user's undo does not casually reverse another user's work. Test
simultaneous edits, deletion, text changes, and reconnect scenarios.

Do not treat the undo stack as a permanent audit log. Do not assume that
a Yjs snapshot automatically provides a user-friendly diff or branching
history.

A restore operation should be explicit and authorized. Decide whether
restore replaces the current document state or creates a new
version/branch before implementing it.

------------------------------------------------------------------------

## 9. Suggested data flow diagram

``` text
                    CONFLUO CLIENT (each participant)
┌─────────────────────────────────────────────────────────────────┐
│ React UI / local interaction state                              │
│       │                                                         │
│       ├── Fabric.js canvas  <── render projection ── Y.Doc       │
│       │                                            │            │
│       │                                            ├── IndexedDB │
│       │                                            │   local copy│
│       │                                            │            │
│       │                                            └── WebSocket│
│       │                                                 │       │
│       ├── HTTPS REST API ───────────────────────────────┼───────┼──┐
│       │                                                 │       │  │
│       └── WebRTC audio ─────────────────────────────────┼───────┼──┤
└─────────────────────────────────────────────────────────┼───────┼──┘
                                                          │       │
                     CONFLUO SERVER                       │       │
┌─────────────────────────────────────────────────────────┼───────┼──┐
│ Hocuspocus collaboration service  <── Yjs updates ──────┘       │  │
│       ├── Active Y.Doc in memory                                │  │
│       ├── Awareness relay (temporary cursors/presence)           │  │
│       └── Persistence adapter ───────────────────────────────┐   │  │
│                                                              │   │  │
│ REST API <── HTTPS requests ──────────────────────────────────┼───┘  │
│       ├── Authentication and authorization                   │      │
│       ├── Board and membership operations                    │      │
│       └── Version creation / restore                         │      │
│                                                              │      │
│ WebRTC signaling service ── signaling messages only          │      │
└──────────────────────────────────────────────────────────────┼──────┘
                                                               │
                                                        PostgreSQL
                                                  ┌────────────────────┐
                                                  │ users              │
                                                  │ boards             │
                                                  │ board_members      │
                                                  │ Yjs updates        │
                                                  │ Yjs snapshots      │
                                                  │ named versions     │
                                                  │ optional assets   │
                                                  └────────────────────┘

WebRTC audio media flows peer-to-peer or through an SFU; it is not stored
in PostgreSQL by default.
```

------------------------------------------------------------------------

## 10. Data ownership and authority

  ------------------------------------------------------------------------
  Data              Authority         Local copy         Durable server
                                                         copy
  ----------------- ----------------- ------------------ -----------------
  Current canvas    Yjs shared        IndexedDB-backed   Yjs updates and
  document          document          Y.Doc              snapshots

  Fabric rendering  Derived from      In-memory Fabric   None
  objects           shared document   canvas             

  Board title/owner REST API +        Cached display     PostgreSQL
                    PostgreSQL        copy               

  Membership/role   REST API +        Cached for UI only PostgreSQL
                    PostgreSQL                           

  Account identity  Authentication    Minimal            PostgreSQL or
                    service +         session/profile    configured
                    PostgreSQL        data               identity provider

  Cursor and live   Current Awareness Yes                None by default
  selection         state                                

  Live audio        WebRTC session    Media              None by default
                                      streams/buffers    

  Local undo stack  Client            Yes                None as ordinary
                    Y.UndoManager                        undo state

  Named versions    REST API +        Optional cached    Snapshot +
                    PostgreSQL        list               metadata in
                                                         PostgreSQL
  ------------------------------------------------------------------------

A cached client value must never override the server's authorization
decision.

------------------------------------------------------------------------

## 11. Security, privacy, and validation

Minimum requirements:

-   Authenticate REST and WebSocket connections.
-   Authorize board access on every connection and protected operation.
-   Validate board IDs, element data, payload sizes, and schema
    versions.
-   Never trust a client-supplied user ID, role, owner ID, or display
    name as proof of identity.
-   Use TLS for HTTPS and secure WebSocket connections (`wss://`) in
    production.
-   Store password hashes using a suitable password-hashing algorithm;
    never store plaintext passwords.
-   Keep signing keys, database credentials, and service secrets on the
    server.
-   Apply rate limits and payload limits to API and collaboration
    connections.
-   Define board deletion and account deletion behavior, including
    snapshots and update logs.
-   Avoid recording voice by default. If recording is ever introduced,
    require explicit product, consent, retention, and access-control
    decisions.
-   Treat board contents as user data and enforce access control on
    exports and version restores.

------------------------------------------------------------------------

## 12. Retention and cleanup policy

Initial recommended policy:

  -----------------------------------------------------------------------
  Data                                Retention approach
  ----------------------------------- -----------------------------------
  Current board state                 Retain until board is deleted under
                                      the product's deletion policy

  Yjs update log                      Retain until safely compacted into
                                      verified snapshots, subject to
                                      recovery requirements

  Checkpoint snapshots                Retain the latest recovery
                                      snapshot(s) and all user-visible
                                      named versions

  Named versions                      Retain until the user or an
                                      authorized admin deletes them,
                                      subject to product policy

  Awareness/presence                  Expire on disconnect/timeout; never
                                      treat as durable history

  WebRTC media                        Transient only; no recording by
                                      default

  Server logs                         Keep operational metadata only for
                                      a defined period; avoid logging
                                      document content, tokens, or audio

  Local IndexedDB cache               May be cleared by the user/browser;
                                      server remains the durable source
                                      for synchronized data
  -----------------------------------------------------------------------

The team must define deletion semantics before launch. In particular,
deleting a board should remove or schedule removal of its updates,
snapshots, versions, and associated assets---not just its `boards` row.

------------------------------------------------------------------------

## 13. Implementation order for a two-person team

### Stage A --- local document contract

-   Define the board document schema and element types.
-   Give every element a stable ID.
-   Keep Fabric.js as a renderer/editor, not the persistence format.
-   Decide whether to use a Y.Doc locally from the first canvas
    milestone. Doing so avoids a later migration from a custom local
    model; if not, keep a clean adapter boundary so the model can be
    migrated deliberately.

### Stage B --- local persistence

-   Add IndexedDB persistence.
-   Test create, edit, close, reload, and reopen.
-   Test browser restart and large boards.
-   Handle schema versioning and corrupt/unsupported local cache cases.

### Stage C --- server persistence

-   Add PostgreSQL users, boards, memberships, and permissions.
-   Add Hocuspocus and a documented Yjs persistence adapter.
-   Verify that updates survive a collaboration server restart.
-   Verify that a new browser can reconstruct the board from
    server-persisted data.

### Stage D --- offline and multi-user synchronization

-   Test two browsers editing different objects.
-   Test two browsers editing the same object/property.
-   Test disconnect, offline edits, reconnect, and convergence.
-   Distinguish local-saved, server-received, and durably-saved status.

### Stage E --- presence and voice

-   Add Awareness for cursor, selection, and viewport.
-   Add WebRTC signaling and audio.
-   Add proximity-based local attenuation.
-   Confirm that presence and audio are not accidentally persisted as
    board content.

### Stage F --- versions, cleanup, and hardening

-   Add snapshots and named versions.
-   Test restore and recovery.
-   Add compaction only after recovery tests pass.
-   Add retention, deletion, permissions, rate limits, and monitoring.

------------------------------------------------------------------------

## 14. Decisions to keep explicit

Before implementation, record the answers to these decisions in the
repository:

1.  **Yjs from day one or later?** Prefer a local Y.Doc from the start
    if Yjs is already the chosen collaboration model.
2.  **Persistence adapter:** Which supported Hocuspocus/Yjs persistence
    implementation is being used, and what exactly does its
    acknowledgement guarantee?
3.  **Snapshot strategy:** When are snapshots created, how are covered
    updates identified, and how is compaction made safe?
4.  **Text editing:** Which fields use `Y.Text` for concurrent
    character-level editing?
5.  **Undo semantics:** Which transaction origins are tracked, and what
    happens when undo interacts with a remote edit?
6.  **Viewport persistence:** Is viewport state only live Awareness, or
    should each user have a saved personal viewport preference?
7.  **Assets:** Are images/files in scope? If yes, use object storage
    for file bytes and PostgreSQL for metadata; do not store large
    binary assets in the Yjs document.
8.  **Deletion and retention:** What happens to boards, snapshots,
    versions, and assets when a user or board is deleted?
9.  **Audio topology:** Start with peer-to-peer for small rooms, or
    introduce an SFU based on measured room-size and reliability needs?

------------------------------------------------------------------------

## 15. Non-negotiable design rules

1.  **Do not use Fabric.js runtime objects as the persisted document
    format.**
2.  **Do not send every pointer movement or audio packet to
    PostgreSQL.**
3.  **Persist local edits locally before depending on the network.**
4.  **Treat Yjs document state as shared canvas truth and Fabric.js as
    its visual projection.**
5.  **Keep account, board metadata, membership, and permissions in the
    backend database.**
6.  **Keep presence ephemeral and voice media transient by default.**
7.  **Distinguish locally saved, server received, durably persisted, and
    peer synchronized.**
8.  **Do not compact old Yjs updates until a verified snapshot can
    recover the board.**
9.  **Do not trust client-side role or permission data.**
10. **Test offline recovery and server restart recovery before calling
    persistence complete.**

This specification is the data ownership contract for Confluo.
Implementation details may evolve, but any change should preserve the
separation between local working state, shared collaborative document
state, durable backend records, and temporary live interaction data.
