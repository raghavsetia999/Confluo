# Confluo — Product Specification

## 1. Product Overview

**Product Name:** Confluo  
**Product Type:** Real-Time Collaborative Spatial Workspace  
**Primary Goal:** Engineering-focused product development  
**Team Size:** Small
**Development Timeline:** 3–4 months  
**Canvas Engine:** Fabric.js  

### Core Value Proposition

Confluo is a real-time, spatial collaboration workspace for remote (WFH) teams. It combines an infinite visual canvas with proximity-based voice communication.

Unlike traditional video conferencing platforms, where everyone participates in a single conversation, Confluo allows team members to move their cursors and avatars around a shared canvas and naturally hear colleagues working nearby.

The goal is to make remote collaboration feel more like working together in a physical office.

## 2. Target Users

- Remote engineering teams.
- Product designers.
- Agile development teams.
- Teams conducting brainstorming sessions.
- Teams performing system architecture reviews and sprint retrospectives.

## 3. Problems We Solve

### 3.1 Zoom Fatigue and Single-Speaker Bottleneck

Traditional video meetings revolve around one shared conversation.

**Solution:** Proximity-based spatial audio allows multiple small conversations to happen simultaneously within the same workspace.

### 3.2 Lost Work During Network Disconnections

Traditional cloud-dependent applications can interrupt work when connectivity is lost.

**Solution:** Local-first document architecture allows users to continue editing previously loaded boards offline and synchronize changes after reconnecting.

### 3.3 Inefficient Visual Synchronization

Transmitting complete canvas states after every modification creates unnecessary network traffic.

**Solution:** Yjs-based CRDT synchronization transmits incremental document updates, allowing concurrent changes to converge without repeatedly transferring the entire document.

### 3.4 Lack of Context in Remote Discussions

Audio conversations often lack a shared visual reference.

**Solution:** Users communicate while interacting with the same visual workspace, with their spatial positions providing additional context.

## 4. Core Product Features

### 4.1 Infinite Collaborative Canvas

- Infinite workspace with smooth pan and zoom.
- Create and manipulate shapes, text, sticky notes and freehand drawings.
- Select, move, resize and delete elements.
- Local undo and redo.
- Grid and alignment support.
- Canvas persistence and restoration.

### 4.2 Real-Time Collaboration

- Multiple users editing the same board.
- Live cursor synchronization.
- User avatars and presence indicators.
- Shared canvas updates.
- Concurrent editing through Yjs CRDTs.
- WebSocket-based communication through Hocuspocus.

### 4.3 Local-First and Offline Support

- IndexedDB-based local persistence.
- Continue editing previously loaded boards offline.
- Store local document updates.
- Automatically reconnect when internet access returns.
- Merge offline and remote changes through Yjs.
- Recover documents after browser refresh or application restart.

### 4.4 Spatial Voice Communication

- Join voice sessions associated with a board.
- Display participants as avatars on the canvas.
- Calculate proximity using canvas coordinates.
- Adjust received audio volume according to distance.
- Support multiple simultaneous conversations.
- Provide microphone mute and leave controls.

### 4.5 Version History

- Create named document snapshots.
- Restore previous versions.
- Maintain revision history.
- Explore historical document states.
- Provide a foundation for future branching and comparison.

## 5. Technical Architecture

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript + Vite |
| Styling | Tailwind CSS |
| Canvas | Fabric.js |
| Client state | Application-level state management |
| Local persistence | IndexedDB |
| CRDT | Yjs |
| Collaboration server | Hocuspocus |
| Communication | WebSockets |
| Backend API | Node.js + Express |
| Database | PostgreSQL |
| Voice communication | WebRTC |
| Voice infrastructure | SFU-based architecture, such as LiveKit |

### Architectural Principles

1. **Local-first:** Local editing must not depend on a successful network request.
2. **Incremental synchronization:** Transmit document updates rather than complete canvas states.
3. **Separation of concerns:** Persistent document data and ephemeral presence data must be handled separately.
4. **Conflict-free convergence:** Yjs manages concurrent document updates.
5. **Server persistence:** Shared document state must survive server restarts.
6. **Extensibility:** Keep the architecture modular without introducing unnecessary infrastructure prematurely.

### Data Ownership

- **Client:** Active canvas rendering, local document state, temporary interaction state and offline persistence.
- **Yjs:** Collaborative document representation and incremental updates.
- **Hocuspocus:** Real-time document synchronization.
- **PostgreSQL:** Durable document storage, user data, board metadata and revision metadata.
- **Presence layer:** Temporary cursor, avatar, viewport and participant information.
- **Voice infrastructure:** Audio sessions and media routing.

Cursor positions and other frequently changing presence information should not be stored as permanent document history.

## 6. Product Development Phases

### Phase 0 — Architecture and Technical Specifications

**Status: Current**

Objective: Establish a clear engineering foundation before implementation.

Deliverables:

- Finalized product requirements.
- System architecture and component boundaries.
- Technology selection.
- Repository and folder structure.
- Database and document data models.
- API and WebSocket contracts.
- Local document schema.
- Collaboration and synchronization flow.
- Development milestones and testing strategy.

**Exit criteria:** Both developers understand the architecture, responsibilities and implementation sequence.

### Phase 1 — Core Canvas (Local-First)

Objective: Build a fully functional canvas without introducing networking complexity.

Features:

- React and Fabric.js integration.
- Infinite pan and zoom.
- Shapes, text and freehand tools.
- Element selection and manipulation.
- Local undo and redo.
- Document serialization and restoration.
- IndexedDB persistence.
- Board creation and reopening.

**Exit criteria:**
- Canvas interactions work reliably.
- Refreshing the browser does not lose saved work.
- Separate boards maintain separate documents.
- Local operations remain independent of network availability.

### Phase 2 — Synchronization and Persistence

Objective: Transform the standalone canvas into a collaborative application.

Features:

- User authentication and authorization.
- PostgreSQL database integration.
- Board ownership and sharing.
- Yjs document integration.
- Hocuspocus WebSocket server.
- Real-time document synchronization.
- IndexedDB-based offline persistence.
- Automatic reconnection and update merging.
- Server-side document persistence.
- Multi-client consistency testing.

**Exit criteria:**
- Multiple users can edit the same board.
- Changes converge across connected clients.
- Offline modifications synchronize after reconnection.
- Documents survive server and browser restarts.

### Phase 3 — Spatial Voice Collaboration

Objective: Introduce proximity-based audio communication.

Features:

- WebRTC audio sessions.
- Participant avatars and positions.
- Canvas-coordinate-based distance calculation.
- Distance-based audio attenuation.
- Microphone mute and leave controls.
- Voice session lifecycle management.
- SFU-based media routing for multi-user sessions.

**Exit criteria:**
- Users can communicate through the same board.
- Nearby participants sound louder than distant participants.
- Multiple conversations can happen simultaneously.
- Voice sessions handle joining, leaving and disconnections reliably.

### Phase 4 — Versioning, Optimization and Polish

Objective: Improve reliability and complete the advanced product experience.

Features:

- Named document snapshots.
- Historical state restoration.
- Revision history interface.
- Branching and revision comparison where feasible.
- Large-canvas rendering optimization.
- Synchronization and storage optimization.
- Error handling and recovery.
- Performance and concurrent-user testing.
- Production deployment and documentation.

**Exit criteria:**
- Users can restore previous document versions.
- Core collaboration workflows are reliable.
- Performance bottlenecks are measured and addressed.
- The application is demonstrable as a complete product.

## 7. Important Engineering Constraints

- Team is small.
- Total development time is approximately 3–4 months.
- Prefer proven libraries over custom implementations.
- Avoid implementing a custom CRDT or synchronization protocol.
- Avoid introducing distributed infrastructure before it is needed.
- Do not transmit complete canvas documents for ordinary updates.
- Keep local editing independent of network availability.
- Test multiple browser instances throughout development.
- Treat offline recovery and concurrent editing as core correctness requirements.
- Spatial audio and advanced version branching must not delay foundational collaboration.

## 8. Success Criteria

Confluo will be considered successful when:

1. Users can create and edit an effectively infinite canvas.
2. Multiple users can collaborate on the same board in real time.
3. Concurrent document modifications converge correctly.
4. Users can continue working during network disconnections.
5. Offline changes synchronize after reconnection.
6. Canvas documents persist across browser and server restarts.
7. Users can communicate through proximity-based spatial audio.
8. Previous document versions can be restored.

## 9. Project Scope and Priorities

**Primary engineering priorities:**

1. Correct local document architecture.
2. Reliable canvas interactions.
3. Incremental CRDT synchronization.
4. Offline recovery and persistence.
5. Real-time multi-user collaboration.
6. Spatial audio.
7. Version history and optimization.

Advanced branching, sophisticated visual diffs, large-scale infrastructure and enterprise-grade scaling are extensions rather than prerequisites for the initial release.

## 10. Product Vision

Confluo aims to make remote collaboration feel natural by bringing visual work and spatial communication into one shared environment.

Instead of switching between a whiteboard, video meeting and messaging application, teams can work, discuss and interact within a single collaborative space.

**Confluo — Work together, naturally.**