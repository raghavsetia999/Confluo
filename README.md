# Confluo

**Confluo** is a real-time collaborative infinite canvas for teams. Users can work together on a shared visual workspace, see each other's presence, and communicate through proximity-based voice chat.

**Current status:** Planning and architecture (Phase 0). The complete application is not yet implemented.

## Planned Tech Stack

| Area | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Canvas | Fabric.js |
| Shared state | Yjs |
| Local persistence | IndexedDB |
| Real-time sync | Hocuspocus, WebSocket |
| Backend | Node.js, TypeScript |
| Database | PostgreSQL |
| Voice | WebRTC |
| Spatial audio | Web Audio API |

## Core Features

- Infinite collaborative canvas.
- Real-time editing across multiple users.
- Offline editing and synchronization after reconnecting.
- Live cursors and user presence.
- Proximity-based voice communication.
- Undo/redo and named board versions.

## Development Roadmap

1. **Local Canvas:** Drawing, editing, and local persistence.
2. **Collaboration:** Authentication, shared boards, and real-time synchronization.
3. **Offline Support:** Reconnection and conflict handling.
4. **Presence & Voice:** Live cursors and spatial audio.
5. **Version History:** Snapshots, restoration, and reliability improvements.

## Documentation

Refer to the `docs/` directory:

- `ARCHITECTURE.md` — System architecture and component interactions.
- `CONFLUO_DATA_STORAGE.md` — Client-side and server-side data storage.
- `DECISIONS.md` — Finalized decisions, deferred choices, and assumptions.

## Project Information

- **Estimated timeline:** 3–4 months
- **Primary focus:** Engineering and system design
- **Current phase:** Phase 0 — Planning and architecture

Confluo aims to make remote teamwork feel like working together in the same physical space.
