<!--
 Copyright (c) Qualcomm Technologies, Inc. and/or its subsidiaries.
 SPDX-License-Identifier: BSD-3-Clause
-->

# Device Connectivity: High-Level Design

**Feature:** `docs/device-connectivity/`
**Status:** Draft
**Review:** Developer decision pending. The developer agreed the decisions in §6 during the design discussion of 2026-12-23 and 2026-12-24. The contract details in §5 and the measurement targets in §7.2 are marked Proposed and were not discussed. Nobody has reviewed this written version yet.
**Next:** The developer chooses review first or implementation. If implementation is chosen, the next step is the LLD for the first section (§8).
**Requirements:** [Device Connectivity Requirements](../requirements/device-connectivity-requirements.md)
**Framework HLD:** none. This document defines the client event channel (§5.6). If other features start using it, its definition may move to a framework document of its own.
**Handover record:** [Extended HLD and discussion record](device-connectivity-hld-extended.md). It records what was discussed and the status of every detail. Where this HLD states a detail more firmly than the record, the record's status label applies.

## Decision summary

| ID | Decision | Status |
|---|---|---|
| ADR-01 | Code is split by what it needs to know. Project-aware use cases and codecs go in `@arc/core`. Adapter authors depend only on a published `@arc/device-sdk`. Node mechanics go in `@arc/device-runtime` | Agreed (package names are working names) |
| ADR-02 | One process per connected target plus one discovery process, all children of the API. Sessions end when the API restarts | Agreed |
| ADR-03 | Two adapter types share one common connection interface. Device adapters declare their communication adapters. Unsupported operations return "not supported" (how that is represented is Proposed). Adapters never block the event loop | Agreed |
| ADR-04 | A project has at most one device target and one simulator target. A target is synced by download (which opens a new project) or push. Reconnecting with a matching file hash is agreed in principle. A device connects only while the project is read-only | Agreed (state names Proposed) |
| ADR-05 | RTC changes only the device, and saving to the project is explicit. Each session has one RTC cache | Agreed |
| ADR-06 | One first-come-first-served queue per target, a per-client limit, and "device busy" during exclusive operations | Agreed |
| ADR-07 | On disconnect, queued commands fail as "not executed" and the running one as "outcome unknown". Nothing is replayed | Agreed |
| ADR-08 | Node's built-in IPC between the API and the device processes | Agreed |
| ADR-09 | Live RTM data is served directly by each device process. The API hands out the address and a token | Agreed |
| ADR-10 | One client event channel for device and project events. Core reacts to device events before clients see them. Project change events come from `edit_actions` after commit | Agreed (routing of device events agreed in principle) |
| ADR-11 | RTM packets are parsed and decoded in the device process, with parsers and decoders that live in `@arc/core` | Agreed |
| ADR-12 | Each client has a bounded buffer for live data: drop the oldest PCM, keep only the latest value of other parameters. Transforms are shared between clients with the same settings | Agreed |
| ADR-13 | Recordings keep raw packets and an index. Audio logging writes WAV during recording. If the disk can't keep up, the recording stops with an error | Agreed |
| ADR-14 | Registrations are shared and reference-counted. They pause and resume across use-case changes and RTGM apply | Agreed |
| ADR-15 | RTGM apply is one exclusive operation: write a copy of the project's data, push it, re-initialize the device, read back calibration | Agreed |
| ADR-16 | REST for requests; plain WebSocket for events and live data | Agreed |
| ADR-17 | One event loop per process. Worker threads only if a measurement requires them | Agreed |
| §5 | Port shapes, resource paths, status codes, event envelope, frame layout | Proposed |

## 1. Context and goals

The backend is offline only today. This design adds device connectivity:
- discovering devices and simulators, and connecting to them;
- RTC;
- RTM: live data, recording and audio logging;
- device notifications;
- RTGM;
- several clients working on the same targets at once.

The expected scale is one to three targets, one of which may be a simulator. Performance and maintainability are the main criteria.

Goals:
- **G1:** Device adapters and communication adapters extend ARC independently, including proprietary ones, without rebuilding ARC.
- **G2:** A failure in one target's code affects neither the other targets nor the API.
- **G3:** Live monitoring adds at most 50 ms (p95), and recording never drops data silently.
- **G4:** The existing rules still hold: core stays framework-free, the API is the only process that owns the database, and project data goes through CQRS.
- **G5:** The client event channel built for devices also carries project change events, for example an AI agent's edit shown in ARC UI.

Non-goals are listed in requirements §6. The main ones:
- remote deployment;
- device processes on another machine;
- sessions that survive an API restart;
- event replay;
- live RTM over QDLC until QLC streams packets.

## 2. Requirements

[Device Connectivity Requirements](../requirements/device-connectivity-requirements.md) has the full list (FR-DC-01 to FR-DC-94, invariants I1 to I9, NFR-DC-01 to NFR-DC-08). The extended record (§2.1) lists which requirements come from the developer's original brief and which come from the discussion.

| Requirement group | Covered by |
|---|---|
| Adapters and extensions (FR-DC-01 to FR-DC-08) | ADR-01, ADR-03, §5.2, S2, S3 |
| Discovery (FR-DC-10 to FR-DC-12) | ADR-02, ADR-03, S3, S4 |
| Targets and connections (FR-DC-20 to FR-DC-31) | ADR-04, §5.4, §5.8, S4 |
| RTC (FR-DC-40 to FR-DC-49) | ADR-05, ADR-06, ADR-07, S5 |
| Notifications and client events (FR-DC-50 to FR-DC-53) | ADR-10, §5.6, S1 |
| RTM (FR-DC-60 to FR-DC-65) | ADR-09, ADR-11, ADR-12, ADR-14, S6 |
| Recording and audio logging (FR-DC-70 to FR-DC-76) | ADR-13, S7 |
| RTGM (FR-DC-80 to FR-DC-85) | ADR-15, S8 |
| Clients (FR-DC-90 to FR-DC-94) | ADR-09, ADR-16, §5.5 to §5.7 |
| Latency, load, responsiveness (NFR-DC-01, 02, 04) | ADR-09, ADR-12, ADR-17, §7.2 |
| Isolation (NFR-DC-03) | ADR-02 |

## 3. Architecture overview

**Status of this section.** The structure shown here is agreed: the components, their responsibilities, the processes and the channels. Some details are not, and they are listed in extended record §7:
- Package names and the `device-codecs` entry-point name are working names.
- In §3.3 and §3.4, these are Proposed examples:
  - endpoint paths;
  - HTTP statuses, such as 202, 200 and 207;
  - event names;
  - message details, such as heartbeats;
  - how work is split into transactions.
- Flow steps that rest on an assumed or proposed choice say so.

### 3.1 Components

```text
Clients: ARC UI, MATLAB helper, browser apps, AI tools
   │ REST requests     │ WebSocket: events          │ WebSocket: live data
   ▼                   ▼                            │ (one per watched target)
┌─ API process ─────────────────────────────────┐   │
│ @arc/api    REST controllers, event gateway    │   │
│ @arc/core   device use cases, RTC cache,       │   │
│             registrations, client events,      │   │
│             device codecs                      │   │
│ @arc/device-runtime client: supervisor, IPC    │   │
│ SQLite (the only process that owns it)         │   │
└──────┬──────────────────────────┬──────────────┘   │
       │ Node IPC                 │ Node IPC         │
       ▼                          ▼                  ▼
┌─ Discovery process ──┐  ┌─ Device process (one per connected target) ─┐
│ all enabled adapters │  │ its device adapter + communication adapter   │
│ discovery, grouping  │  │ command queue, notifications, file transfer  │
└──────────────────────┘  │ RTM: parse → record → decode → deliver       │
                          │ live-data WebSocket (loopback, token)        │
                          └──────────────────┬───────────────────────────┘
                                             ▼
                     QUTS service · QLC library and diag port · TCP · simulator
```

| Component | Lives in | Responsibility |
|---|---|---|
| Device REST endpoints, event gateway | `@arc/api` | HTTP and WebSocket contracts. Wires the core ports to their implementations |
| Device use cases | `@arc/core` | Project–target records, sync and mode rules, RTC GET/SET and the RTC cache, save to project, RTM registrations and decode descriptions, recording control, RTGM validation and apply, reactions to device events, project change events |
| Device codecs | `@arc/core`, separate `device-codecs` entry point | RTM packet parser and parameter encoder/decoder, built on the existing `serializeParameterData`, `BinaryDataReader` and `BinaryDataWriter` |
| Runtime client and supervisor | `@arc/device-runtime`, running in the API process | Implements the core device port. Starts, watches and stops the discovery and device processes |
| Discovery process | `@arc/device-runtime` | Loads the enabled adapters, discovers devices, groups results by device identity |
| Device process | `@arc/device-runtime` | One target: connection lifecycle, command queue, notifications, file transfer, RTM pipeline, recording, live-data server |
| Adapter SDK | `@arc/device-sdk` | The contracts adapter authors implement (§5.2) |
| Adapters | Separate packages | Communication adapters: QUTS, QDLC, TCP/IP. Device adapters: mobile, Windows PC, IoT, simulator |

### 3.2 Packages

| Package | Status | Depends on | Must not depend on |
|---|---|---|---|
| `@arc/core` | Existing | `zod`, `uuid` | Node APIs, NestJS, TypeORM, any device package |
| `@arc/device-sdk` | New; published for adapter authors | TypeScript types only (plus `zod` if manifest validation is shared) | `@arc/core`, `@arc/device-runtime` |
| `@arc/device-runtime` | New | `@arc/core` (port types and `device-codecs`), `@arc/device-sdk`, `@arc/logger`, a WebSocket library | NestJS, TypeORM, `@arc/persistence` |
| `@arc/api` | Existing | Adds `@arc/device-runtime` | No new restriction |
| Adapter packages | New and separate. Open-source ones may live in this repo under a new workspace folder | `@arc/device-sdk` as a peer dependency | `@arc/core`, `@arc/api`, `@arc/device-runtime` |

Rules:
- **Proposed, not discussed:** core defines its own device types, and `@arc/device-runtime` translates between SDK types and core types, so neither the published SDK nor private core types leak into the other.
- Placement rule, agreed with ADR-01: logic with no framework dependency goes in core unless that costs performance or readability. Code that needs Node goes in `@arc/device-runtime`. Existing code is refactored for reuse where that helps: the open-file flow, file generation, codecs, and the local access policy.

### 3.3 Channels

| | Between | Carries | Mechanism |
|---|---|---|---|
| A | Clients → API | Requests | REST over loopback HTTP |
| B | API → clients | Events | WebSocket `/arc-api/v1/events` (§5.6) |
| C | API ↔ discovery and device processes | Control, events, heartbeats | Node IPC (`fork` with advanced serialization) (§5.3) |
| D | Device process → clients | Live RTM data | One WebSocket per device process, loopback only, with a token from the API (§5.7) |
| E | Device process ↔ API | Downloaded files, files to push, the RTGM copy | Files in the data folder |
| F | Device process → disk | Recordings: raw packets, index, WAV | Files in the data folder |

### 3.4 Main flows

**F1. Open a device as a new project (device first).**
1. The client calls `POST /devices/{deviceId}/open-as-project` and gets `202` with an operation ID.
2. Core asks the runtime to connect. The supervisor forks a device process, which loads the chosen adapter pair, opens the connection and checks the device's services.
3. In an exclusive download, the device process writes the ACDB and workspace files to the data folder.
4. Core runs the existing `UploadFileCommand` on those paths. In a separate transaction, it then records the device as the new project's target, synced by download.
5. Clients receive progress, `project.created`, a target-state event and completion.

**F2. Connect from an existing project, then sync.**
1. The project must have no edit session.
2. Core connects the device as in F1, step 2.
3. The user syncs in one of two ways. Nothing has to be pushed before a download.
   - **Push:** core writes the project's files with the existing file generation (`DownloadFileQuery`). The device process pushes them as an exclusive operation, and the target becomes synced by push.
   - **Download:** as F1, step 3 onwards. The download opens a new project, which takes over the device.
4. A simulator is started from the project's current state, including uncommitted changes, and is synced from the start.
5. Not decided: whether a push is allowed after a Tuning or Designer session has started (extended record, P30).

**F3. RTC SET.**
1. Core checks that the target is synced and that the parameter's tool policy allows the write.
2. Core encodes the value with the project's definitions, through the RTC cache.
3. The request travels through the port and IPC into the target's queue. The queue checks for "device busy" and the client's limit, then the device driver sends the command over the connection.
4. Core updates the cache. The client gets 200 or 207, and other clients get `calibration.changed`.

**F4. RTM subscription and live data.**
1. Core checks the module's `rtmLogCode` and RTM parameters, and that the module is in an active use case.
2. Core creates the registration, or shares an existing one, and builds the decode description.
3. The device process turns monitoring on for the first user, and returns the live-data address and a token, which the API passes to the client.
4. The client opens the live-data WebSocket.
5. Each packet then flows: connection → device adapter (removes the device envelope) → core parser (identifies log code and module) → recording tap (unmodified packet plus index) → core decoder → per-client transforms and buffers → frames to the client.
6. Status of this flow:
   - **Agreed:** decoding happens in the device process with core's code; recording sits before decoding and stores unmodified packets.
   - **Assumed:** the split between the adapters and core.
   - **Proposed:** the checks in step 1 (extended record, P16).
   - **Open:** which bytes are recorded (P26).

**F5. Device notification, for example a CKV change.**
1. The device adapter turns the device's notification into a common event.
2. The device process sends it over IPC, in device order.
3. Core clears the affected cache entries and updates registrations and target state. That core reacts before clients see the event is agreed in principle only; the delivery rules are agreed (ADR-10).
4. Then the event goes to subscribed clients.

**F6. RTGM apply.**
1. Core checks the RTGM rules, then writes a copy of the project's latest data, including uncommitted Designer edits.
2. The device process runs one exclusive operation:
   - pause registrations (recordings mark a gap);
   - push the copy;
   - re-initialize the device;
   - read back the calibration of the affected use case.

   Other commands get `DEVICE_BUSY` in the meantime. It is not decided whether the busy period already starts while the copy is being written in step 1 (extended record, P24).
3. Core sets the device baseline to the pushed copy and stores the read-back values in the cache.
4. Registrations resume, or end if their module was removed, and clients receive events.

**F7. Disconnect or device-process crash.**
1. Queued commands fail as "not executed", and the running command as "outcome unknown".
2. Recordings are closed, or kept and marked incomplete after a crash.
3. Registrations end and the cache is cleared.
4. The target shows disconnected or failed, clients receive events, and the device process exits or is already gone.

### 3.5 Patterns

These are pragmatic choices, with no external citation needed:
- **Ports and adapters** for the core boundary.
- **Plugins** discovered from manifests.
- **Bulkheads:** one process per target, so one failure stays contained.
- **A supervisor** for child processes.
- **A serial executor per target.**
- **Event notification with thin events:** events carry references only, and clients re-read what they need.
- **Publish after commit.**
- **Bounded buffers:** drop the oldest data and keep only the latest value for live delivery; stop with an error on overrun for recording.

## 4. Sections

**Status: Proposed** (extended record, P20). This split into sections and their order have not been discussed.

| # | Section | Responsibility | Depends on | LLD | Status |
|---|---|---|---|---|---|
| S1 | Client event channel and project change events | Event WebSocket, envelope, topics, sequence numbers, `ClientEventPort`, change events derived from `edit_actions` | None | `lld/client-events-lld.md` (not written) | Not started |
| S2 | Device runtime foundation | The two new packages, supervisor, IPC protocol, discovery and device processes, extension loading, logging, `QueryHandler` returning `Promise` | None | `lld/device-runtime-lld.md` (not written) | Not started |
| S3 | Adapter SDK and first adapters | SDK contracts and event types. TCP/IP and simulator adapters first, then QUTS and QDLC | S2 | `lld/adapter-sdk-lld.md` (not written) | Not started |
| S4 | Targets and connection lifecycle | Discovery API, connect and disconnect, download, push, open device as project, target records, sync and mode rules, simulator start, use-case start and stop (assumed requirement, FR-DC-30), connection events | S1, S3 | `lld/targets-lld.md` (not written) | Not started |
| S5 | RTC | GET and SET, command queue, busy and disconnect results, RTC cache, reactions to CKV and use-case changes, save to project | S4 | `lld/rtc-lld.md` (not written) | Not started |
| S6 | RTM live monitoring | Registrations, decode descriptions, parser and decoder in core, pipeline, transforms, live-data channel, MATLAB helper | S5 | `lld/rtm-lld.md` (not written) | Not started |
| S7 | Recording and audio logging | Raw recording and index, WAV writer, overrun handling, recordings API, conversions | S6 | `lld/recording-lld.md` (not written) | Not started |
| S8 | RTGM | Designer edits while connected, validation, exclusive apply, read-back, the three states | S5, S6 | `lld/rtgm-lld.md` (not written) | Not started |

Notifications have no section of their own. S3 defines the event types, S4 the connection events, S5 the calibration events and S6 the registration events.

## 5. Cross-section contracts

An LLD may not change these without coming back to this HLD. Everything in this section is **Proposed**: names and shapes are finalized in the LLD named in each subsection, but the responsibilities are fixed by the ADRs.

### 5.1 Core ports (finalized in the S1 and S2 LLDs)

```typescript
// @arc/core: plain TypeScript, no Node types. Implemented in @arc/device-runtime.
export interface DeviceRuntimePort {
  listDevices(): Promise<readonly DiscoveredDevice[]>;
  connect(request: ConnectTargetRequest): Promise<TargetSessionInfo>;
  disconnect(sessionId: TargetSessionId): Promise<void>;
  /** Queued per target, one at a time. Rejected with DEVICE_BUSY during an exclusive operation. */
  execute(sessionId: TargetSessionId, command: DeviceCommand): Promise<DeviceCommandResult>;
  /** Download, push, RTGM apply. Other commands get DEVICE_BUSY until it ends. */
  runExclusive(sessionId: TargetSessionId, operation: ExclusiveOperation): Promise<ExclusiveOperationResult>;
  updateMonitoring(sessionId: TargetSessionId, plan: MonitoringPlan): Promise<MonitoringState>;
  grantLiveDataAccess(sessionId: TargetSessionId, clientInstanceId: string): Promise<LiveDataAccess>;
  controlRecording(sessionId: TargetSessionId, request: RecordingRequest): Promise<RecordingState>;
  onEvent(listener: (event: DeviceRuntimeEvent) => void): () => void;
}

// @arc/core: implemented by the API's event gateway.
export interface ClientEventPort {
  /** Project change events: call only after the producing transaction has committed. Never throws. */
  publish(event: ClientEvent): void;
}
```

- Command and query handlers receive these ports through `CommandHandlerDependencies` and `QueryHandlerDependencies`. The former already has an `// Event Bus` placeholder.
- Device reads (RTC GET, the device list) are asynchronous queries. `QueryBus` already awaits handlers; S2 changes the `QueryHandler.handle` return type to `Promise` (known issue 2 in `CLAUDE.md`).
- Device commands carry semantic operations, for example "get these parameters of this module instance", together with payloads core has encoded. The device adapter turns them into device protocol messages.

### 5.2 Adapter SDK (finalized in the S3 LLD)

```typescript
// @arc/device-sdk. Every method is asynchronous and must not block the event loop.
// Blocking native calls (for example QLC's) run on the adapter's own thread.
export interface CommunicationAdapter {
  readonly id: string;                                  // e.g. 'quts', 'qdlc', 'tcpip'
  discover(sink: EndpointSink): Promise<StopDiscovery>; // endpoint arrival and removal
  open(endpoint: EndpointRef): Promise<Connection>;     // EndpointRef is opaque to device adapters
}

/** The one interface every mechanism implements. Device adapters use only this. */
export interface Connection {
  request(command: Uint8Array, options?: {timeoutMs?: number}): Promise<Uint8Array>;
  onPacket(listener: (packet: Uint8Array, receivedAtMs: number) => void): () => void;
  onStateChange(listener: (state: ConnectionState) => void): () => void;
  transferFile(transfer: FileTransfer): Promise<TransferResult>; // NOT_SUPPORTED if the mechanism has none
  close(): Promise<void>;
}

export interface DeviceAdapter {
  readonly id: string;
  recognize(endpoint: EndpointInfo): DeviceIdentity | undefined;
  attach(connection: Connection): Promise<DeviceDriver>; // checks services, reports capabilities
}
// DeviceDriver holds the capabilities and the device operations: RTC (including device-specific
// calibration operations), monitoring, files, use cases, apply. Each operation returns
// NOT_SUPPORTED when the device or mechanism cannot do it.
```

- **Manifest.** Each adapter package has one manifest stating:
  - id;
  - kind (device or communication);
  - version;
  - supported SDK major version;
  - platforms;
  - entry module.

  Device adapters also list the IDs of the communication adapters they support.
- **Device events.** The SDK defines the common device event types (§5.6). Device adapters turn device-specific notifications into them.

### 5.3 Messages between the API and device processes (finalized in the S2 LLD)

```typescript
type RuntimeMessage =
  | {kind: 'request'; id: string; method: string; params: unknown; traceparent?: string}
  | {kind: 'response'; id: string; result?: unknown; error?: RuntimeError}
  | {kind: 'event'; seq: number; type: string; data: unknown}
  | {kind: 'heartbeat'};
```

- **Transport.** Device processes are started with `child_process.fork` and `serialization: 'advanced'`, so binary payloads travel as `Uint8Array` without base64. Both ends validate messages with `zod`.
- **Ordering.** Responses and events share the channel, so device order is preserved.
- **Heartbeats.** If a device process misses heartbeats for the configured time, the supervisor stops it and reports the session as failed.
- **No large data.** Files go through the data folder, and live RTM data through the device process's own WebSocket.

### 5.4 Targets: rules and states (finalized in the S4 LLD)

Target states, with Proposed names: `disconnected → connecting → checking_services → connected → syncing → synced`. From `synced`, the target moves to `busy` while an exclusive operation runs, and back afterwards. Any state can become `failed`, and any connected state can become `disconnected`.

**Synced** means ARC knows which files the target is running, because in this connection ARC:
- downloaded them, which created the project;
- pushed them; or
- started the simulator from them.

It does not mean the project and the target are identical now. Tuning values and pending Designer edits may differ afterwards; saving to the project and RTGM apply exist to handle those differences.

| Rule | Requirement |
|---|---|
| Discovery is the only device operation outside a project. The one exception is the device-first operation, which creates its project as it runs | FR-DC-10 |
| A project has at most one device target and one simulator target. A device is a target of one project at a time | FR-DC-20 |
| A device connects only while the project has no edit session | FR-DC-21 |
| While a device is connected, Tuning and Designer sessions can start, but DiffMerge and DiscoveryWizard cannot | FR-DC-22 |
| A device with no project is opened as a new project in one operation: connect, download, open, record the target | FR-DC-24 |
| A download always opens a new project, which becomes the device's project. For an existing project, the user syncs by push, or by a download that opens a new project. Nothing has to be pushed before a download | FR-DC-25 |
| RTC, RTM and RTGM require `synced` | FR-DC-27 |
| A device that reports a file hash matching its last download or push counts as synced on reconnect. This is agreed in principle; details in extended record P28 | FR-DC-27 |
| A device without a hash downloads again. Pushing instead is assumed acceptable, but not confirmed | FR-DC-27 |
| A simulator starts from the project's current state and runs in any mode. In DiffMerge it only confirms the merge: no SET, push or apply | FR-DC-29 |
| Each change names its target. ARC does not enforce one target at a time | FR-DC-44 |

Not decided, all in the extended record:
- **P29:** what happens to the session's cache, registrations, subscriptions and recordings when a download moves the device to a new project.
- **P30:** whether a push is allowed after an edit session has started.

Persisted target record. Storing a record is agreed. These fields are the working assumption only:
- the project;
- the kind (device or simulator);
- the device identity;
- the communication adapter used last;
- the time and kind (download or push) of the last sync;
- the file hash, when the device provides one.

The live state is kept in memory only, so after an API restart every target shows `disconnected`.

### 5.5 REST resources and status codes (finalized in the S4 to S8 LLDs)

All paths are under `arc-api/v1`.

| Resource | Purpose |
|---|---|
| `GET /devices` | Discovered devices, grouped by identity, with their mechanisms |
| `POST /devices/{deviceId}/open-as-project` | Device first: connect, download, open, record the target (long operation) |
| `GET`, `POST /projects/{projectId}/targets` | List targets with their live state; connect a device or start a simulator |
| `POST /projects/{projectId}/targets/{targetId}/push` and `.../download` | Sync (long operations) |
| `POST /projects/{projectId}/targets/{targetId}/disconnect` | End the session; the target record stays |
| `.../targets/{targetId}/spf-modules/{spfModuleSystemId}/cal-data/...` | RTC GET and SET. Reuses the offline cal-data DTO shapes and their 200 and 207 per-parameter results |
| `.../targets/{targetId}/usecases/{usecaseSystemId}/start` and `.../stop` | Use-case control, where the adapter supports it |
| `.../targets/{targetId}/monitoring/subscriptions` | Create subscriptions (the response includes live-data access) and delete them |
| `.../targets/{targetId}/recordings`, `GET /recordings/...` | Start and stop recordings; list them, download their files, request conversions |
| `.../targets/{targetId}/apply-graph-changes` | RTGM apply (long operation) |
| `GET /operations/{operationId}` | Status of a long operation |

Long operations return `202 Accepted` with an operation ID. Progress and completion also arrive as events.

Device failures map to statuses as follows. The `add-issue` skill adds each issue code.

| Situation | Status | Issue code |
|---|---|---|
| Target not synced, or not connected | 409 | `DEVICE_NOT_SYNCED`, `DEVICE_NOT_CONNECTED` |
| A device connects while the project has an edit session | 409 | `PROJECT_SESSION_ACTIVE` |
| An exclusive operation is running on the target | 503 with `Retry-After` | `DEVICE_BUSY` |
| The client's queued-command limit is reached | 429 with `Retry-After` | `DEVICE_QUEUE_FULL` |
| The target disconnected before the command ran | 409 | `DEVICE_COMMAND_NOT_EXECUTED` |
| The target disconnected while the command ran | 502 | `DEVICE_OUTCOME_UNKNOWN` |
| The device did not answer in time | 504 | `DEVICE_TIMEOUT` |
| The device rejected the command | 502 | `DEVICE_COMMAND_FAILED` |
| The target or mechanism can't perform the operation | 422 | `DEVICE_OPERATION_NOT_SUPPORTED` |
| An RTGM change breaks a rule | 422 | One code per rule (S8 LLD) |
| `start-session` for DiffMerge or DiscoveryWizard while a device is connected | 400, the same status as today's "session already active" | `DEVICE_CONNECTED` |

### 5.6 Client event channel (finalized in the S1 LLD)

- **Connecting.** Each client opens one WebSocket at `/arc-api/v1/events`. Browsers can't set custom headers on a WebSocket, so the client's first message carries its client instance ID and protocol version.
- **Topics.** The client subscribes to topics: `devices`, `project:{projectId}`, `target:{targetId}`.
- **Server message.** `{topic, seq, type, occurredAt, originClientInstanceId?, data}`. `seq` increases per topic.
- **Delivery.** Events are sent live, with no replay. After connecting or reconnecting, a client reads the current state and then applies events. A gap in `seq` means "re-read the state". Not decided: how a client switches from the state it read to live events without missing or repeating any (extended record, P25).
- **Project change events.**
  - After a command commits, core reads the `edit_actions` rows that share the command's `group_id` and publishes their entity references (`{entityType, systemId, changeType}`).
  - Opening a file, committing, discarding, starting or ending a session, and deleting a project publish their own events.
  - The API sets `originClientInstanceId` from the request context. The originating client already has the side effects in its response, so it can ignore its own events.
- **Device events.** Core publishes them after its own reactions (cache, registrations, target state).
- **Content.** Events carry references and small values only, never rendered text.

Initial event types:
- `devices.changed`;
- `target.state_changed`;
- `operation.progress`;
- `operation.completed`;
- `device.ckv_changed`;
- `device.usecase_started`;
- `device.usecase_stopped`;
- `calibration.changed`;
- `monitoring.paused`;
- `monitoring.resumed`;
- `monitoring.ended`;
- `recording.state_changed`;
- `project.entities_changed`;
- `project.created`;
- `project.session_started`;
- `project.session_ended`;
- `project.changes_committed`;
- `project.changes_discarded`.

In code they are defined as a const object, per code convention 2.

### 5.7 Live data channel (finalized in the S6 LLD)

- **Address.** The address and token come from creating a subscription; clients never build addresses themselves. The address is built from configuration, which today means `127.0.0.1` and a port the OS assigns.
- **Connections.** One connection per client per target carries all of that client's subscriptions on that target.
- **Access control.** The API issues the token over IPC. It is single-use and expires if it is not used within a configured time (default 30 s). The device process checks the token and applies the same Origin and Host checks as the API's `local-access-policy.ts`, which moves to a shared place. A missing, invalid or expired token is refused during the WebSocket handshake with 403.
- **Frames.** PCM is sent as binary frames, never JSON. Parameter values are sent as compact JSON or binary. Every frame carries the subscription ID, a sequence number, the device timestamp and flags (dropped, gap, paused).

### 5.8 Transactions and persistence

- **No device calls inside a transaction.** A handler reads project data, calls the device, and then writes in a short transaction only if something must be stored (target records, sync state).
- **Open device as project.** The download runs without a transaction. The existing `UploadFileCommand` follows, then the target record is created in its own transaction. If a later step fails, the project created so far stays as an ordinary project, and the operation reports which step failed.
- **Save to project** uses the existing Tuning-mode calibration commands.
- **Project change events** are published only after commit (I9). Device events and operation progress are published as they happen.
- **New schema:** one target table, created in S4 through the single-migration workflow. Sessions, registrations, the RTC cache and recording state exist only at runtime. Recordings are files with their own index in the data folder, not database rows; S7 confirms this.

### 5.9 Existing contracts this design changes

| Contract | Change | Section |
|---|---|---|
| `SESSION_MODE` in core and persistence, and the API's `SessionMode` DTO | Stop using `SIMULATION`, `CONNECTED` and `DISCONNECTED` for connectivity; target state replaces them. No command allows these modes, but `start-session` currently accepts them. Exactly how they change is Proposed (extended record, P13) | S4 |
| `PROJECT_TYPE` (`OFFLINE`, `DEVICE`) | No longer decides whether a project can connect; at most it records where the project came from | S4 |
| `POST /projects/{projectId}/start-session` | New rejection while a device is connected (§5.5) | S4 |
| `CommandHandlerDependencies`, `QueryHandlerDependencies` | Gain the device port and the client-event port | S1, S2 |
| `CommandBus` | Publishes project change events after a successful command | S1 |
| `QueryHandler.handle` | Returns `Promise` | S2 |
| `@arc/core` exports | New `device-codecs` entry point | S6 |
| `local-access-policy.ts` | Moves to a shared place so device processes can use it | S6 |
| Desktop distribution ADR-4 | Device processes are children of the API, not runtime-host services (ADR-02) | S2 |

## 6. Key decisions

The developer agreed the core choice of each ADR in the design discussion of 2026-12-23 and 2026-12-24. Within an ADR, a detail marked Proposed, assumed, agreed in principle, or "not decided" keeps that status. The extended record has the full basis for each label.

### ADR-01. Package boundaries: split by what each part needs to know

- **Context.** Device work needs three things:
  - project definitions, for encoding, decoding and validation;
  - Node facilities: processes, sockets and native SDKs;
  - a stable contract for adapters released independently of ARC.
- **Decision.** As in §3.1 and §3.2:
  - core holds the project-aware use cases and the codecs;
  - `@arc/device-sdk` is the only ARC package adapter authors use;
  - `@arc/device-runtime` holds the Node mechanics and never touches the database;
  - the placement rule in §3.2 applies.
- **Alternatives.**
  - Everything in the existing structure: adapters would build against `@arc/core`, which is private and changes often, and process and stream handling would sit next to REST code.
  - A separate device subsystem with its own database reads: a second process reading the database, duplicated codecs, and project data read outside CQRS.
- **Consequences.** Two new packages and one new core entry point. The package and entry-point names are working names. How many core ports there are is Proposed (extended record, P1). Manifest fields and the version-compatibility rule, for example stating an SDK major version, are Proposed (P3).

### ADR-02. Processes and failure domains

- **Context.** Native SDKs can block or crash; QLC, for example, serves one device per process and its calls block. A failure in one target must affect neither the other targets nor the API.
- **Decision.**
  - The API forks one device process per connected target, plus one discovery process.
  - Adapters never load in the API process.
  - A crashed discovery process restarts. An adapter that keeps crashing it is disabled and reported.
  - Device processes are never restarted automatically. If one crashes, its session ends, its registrations end, and clients get an event. Once the user connects the target again, clients subscribe again and get a new live-data address.
  - When the API exits, device processes close their recordings, release their devices and exit, the same rule the API follows towards the runtime host.
  - Sessions do not survive an API restart.
- **Alternatives.**
  - Device code inside the API process: no isolation.
  - One shared device process, optionally with a worker thread per device: a native crash still ends every session.
  - A device-manager service under `@arc/runtime-host`: sessions would survive API restarts, but the API would have to reconnect to the manager and rebuild state after every restart.
- **Consequences.**
  - Two to four extra Node processes for one to three targets, at tens of MB each.
  - A short start-up delay on connect.
  - The design departs from desktop distribution ADR-4, which expected device services in `services.json`, because device processes are created per connection.
- **Evolution.** The manager-service option stays open, because the IPC message format (§5.3) does not depend on the transport.

### ADR-03. Adapter model

- **Decision.**
  - **Communication adapters** discover endpoints on their mechanism and open one connection per device.
  - **Device adapters** own the device protocol: service checks, capabilities, building commands, removing packet envelopes and translating notifications. They use only the common `Connection` interface (§5.2).
  - **Pairing.** Each device adapter declares the communication adapters it supports. ARC offers a pair when both are installed and load.
  - **Unsupported operations** return "not supported", and the capabilities reported at connect show what is available. The concept is agreed; whether it is a `NOT_SUPPORTED` result status or something else is Proposed (extended record, P2).
  - **No blocking.** Every adapter method is asynchronous. Blocking native calls run on the adapter's own thread.
- **Alternatives.**
  - Each mechanism publishes its own channel API: device adapters would be tied to specific mechanisms.
  - One adapter per device-family and mechanism pair: N × M packages.
- **Consequences.** The `Connection` interface must suit three very different mechanisms:
  - a service API (QUTS);
  - a library with one global session per process, blocking calls, no device listing and no packet stream yet (QLC);
  - a byte stream (TCP).

  For QDLC, the agent proposes, without discussion so far, turning off QLC's built-in automatic recovery so that ARC decides when a device counts as disconnected. Until QLC streams packets, QDLC offers commands only. A device's diag port is exclusive, so QUTS and QDLC can't use the same device at the same time.

### ADR-04. Targets, sync and modes

- **Decision.** The rules in §5.4. The state names there are Proposed.
- **Alternatives.**
  - Automatically matching an existing project with a device: not required.
  - A match check on every connect: unnecessary, because download and push create the match themselves.
  - Treating the device and the simulator as edit-session modes: that would stop them running at the same time.
- **Consequences.** The project and session concepts change, which is agreed in principle. Exactly how the three old session modes and `PROJECT_TYPE` change, and the design of the target table, are Proposed (§5.9, §5.4; extended record, P12 and P13).

### ADR-05. RTC writes only to the device; one RTC cache per session

- **Decision.**
  - An RTC SET changes the device only. Saving device values to the project is an explicit action that uses the existing Tuning-mode commands.
  - Each session has a cache in core. It holds the project data RTC needs (definitions, instance IDs, payload layouts, project values) and the last-known device values.
  - The cache is cleared whenever something can change the calibration data or which data applies. That includes at least CKV changes, GKV or use-case changes, SETs, RTGM apply, project edits that affect it, and disconnection.
- **Alternative.** Write each SET to the project too: after a partial failure, the device and the database could disagree.
- **Consequence.** Device values never replace project values silently (I5).

### ADR-06. Command ordering

- **Decision.**
  - Each device process runs device commands one at a time, first come, first served, across all clients.
  - A client's own commands keep their order if the client waits for each response.
  - Each client has a limit on queued commands.
  - During exclusive operations (download, push, RTGM apply), new commands are rejected immediately with `DEVICE_BUSY`. Not decided: what happens to commands already queued when an exclusive operation is requested (extended record, P23). The suggestion is that they run first and new commands are rejected from the moment the operation is accepted.
  - The backend does not merge repeated SETs. The UI limits how often it sends them, for example while dragging a slider.
- **Alternatives.**
  - Per-client queues served in turn: breaks arrival order across clients.
  - Priority lanes: reads could overtake earlier writes.

### ADR-07. Disconnect while commands are queued

- **Decision.**
  - Queued commands fail as "not executed". The running command fails as "outcome unknown", because the device may have applied it. The issue-code names (`DEVICE_COMMAND_NOT_EXECUTED`, `DEVICE_OUTCOME_UNKNOWN`) are Proposed.
  - Nothing is replayed after reconnecting.
  - The session's RTC cache is cleared, its registrations end, its recordings close, and a disconnect event is sent.
- **Alternative.** Hold the commands and replay them after reconnecting: unsafe once the device has rebooted or been synced again.

### ADR-08. Node IPC between the API and device processes

- **Decision.** `child_process.fork` with advanced serialization. The envelope and heartbeats in §5.3 are Proposed details.
- **Alternative.** A local socket per device process: only needed if device processes must outlive the API, which ADR-02 rules out.

### ADR-09. Live RTM data served directly by device processes

- **Context.** The API's main thread is sometimes busy, for example opening a large file or collecting garbage. Live data must not wait for it.
- **Decision.** Each device process serves its live data on its own local WebSocket. When a client subscribes, the API returns the address and a short-lived token. The device process checks the token and applies the API's local access rules. The token rules and frame format in §5.7 are Proposed.
- **Alternatives.**
  - Relay live data through the API.
  - One shared stream gateway, either a process or a worker thread in the API: an extra hop, and one thread and one point of failure for every target's live data.
- **Consequences.** One extra port per device process, and one data connection per client for each target it watches.
- **Remote clients later.** Either expose those ports with TLS and the same token check, or put a gateway in front. Clients don't change, because they always use the address the API returns.

### ADR-10. One client event channel

- **Decision.**
  - **Device events.** Adapters turn device notifications into common events, and the device process sends them over IPC in device order. Core reacts first, then the gateway pushes them to clients. This routing is agreed in principle: the developer asked to reuse this mechanism for project events, and explicitly agreed the delivery rules as part of that.
  - **Project change events** come from `edit_actions` after commit. They carry references only, and the API adds the originating client instance from the request context.
  - The channel itself is described in §5.6.
- **Alternatives.**
  - Device processes push events straight to clients: clients could see an event before core has reacted to it.
  - Each handler publishes its own events: dozens of handlers to change, and a missed one leaves clients out of date.
  - One general "project changed" event: clients reload too much.
- **Consequences.** This is a new cross-cutting mechanism that is useful beyond devices. S1 can ship before device support.

### ADR-11. Where packets are parsed and decoded

- **Decision.** Parsing and decoding happen in the device process with core's code. That much is agreed; the developer added that the RTM packet parsers belong in core. The layering below was stated by the agent and not contested. Each layer handles one level of wrapping:
  - the communication adapter removes the transport framing;
  - the device adapter removes the device envelope;
  - core's RTM packet parser and parameter decoder, from the `device-codecs` entry point, do the rest inside the device process.

  The decoder uses a decode description that core builds from the project's definitions when a client registers. PCM stays as binary sample arrays, split by channel.
- **Alternative.** Decode in each client: every client type would need its own decoder.
- **Consequences.** One decoder, shared with the offline calibration path. Device processes load only core's codec modules.

### ADR-12. Live delivery

- **Decision.**
  - Each client has a bounded buffer per target, about 250 ms.
  - When the buffer is full, ARC drops the oldest PCM frames and keeps only the latest value of other parameters, and marks the gap.
  - Delivery never waits for a client.
  - Transforms (resampling, channel selection, update-rate limits) run once per distinct setting, and clients with the same setting share the result.
  - Frames are batched to each client's update rate.
- **Alternatives.**
  - Waiting for slow clients: one slow client delays everyone.
  - Dropping the newest data instead: latency grows.

### ADR-13. Recording and audio logging

- **Decision.**
  - **Tap point.** Recording taps the stream after parsing, before decoding and before live delivery.
  - **What is written.** The packets, unmodified ("exactly as received"; agreed), plus an index: time, log code, module and decode description. Which bytes "as received" means is not decided (extended record, P26): the packet as the device adapter hands it over, which is suggested, or the raw transport bytes.
  - **Ownership.** Recordings belong to the backend. They continue after the client that started them disconnects, and stop when asked, at a configured limit, or on disconnection.
  - **Disk too slow or full.** Writes go through a bounded buffer. If the disk can't keep up for longer than the buffer covers, or fills up, the recording stops with an error, and the file is kept and marked incomplete.
  - **Audio logging** writes WAV files during recording, with the same buffer and overrun rules. WAV headers are finalized at stop. After a crash, a WAV header can be rewritten from the file's own length. The raw packets are kept by default; making them optional for long audio sessions is Proposed.
  - **Other formats.** CSV and MATLAB conversions run on request.
  - **During an RTGM apply,** recordings mark the gap and continue once monitoring resumes.
  - **Comparison.** Each recording names its target, so simulator and device recordings of the same project can be compared.
- **Alternatives.**
  - Decoded data only: CPU cost while recording, and a decoding bug spoils the only copy.
  - Raw and decoded data always: twice the writing.
  - WAV converted when logging stops, or on request: the user waits.

### ADR-14. Monitoring registrations

- **Decision.**
  - There is one registration per target, module instance and log code. Core counts its users: client subscriptions and recordings.
  - Monitoring on the device is turned on for the first user and off after the last.
  - A registration pauses when its use case stops or during an RTGM apply, and resumes automatically when the module is active again. During an RTGM apply it resumes only after the whole exclusive operation, read-back included, has finished.
  - It ends if its module no longer exists, or the target disconnects.
  - A client's subscriptions end when the client's event connection closes.
- **Alternative.** End the registration and let clients register again: every client must notice, and recordings stop.

### ADR-15. RTGM apply

- **Decision.**
  - Core first checks the rules: no new subgraphs, a valid graph, and device support.
  - Core writes a copy of the project's latest data, including uncommitted Designer edits, with the existing file generation.
  - One exclusive operation then pushes the copy, re-initializes the device, and reads back the calibration of the affected use case into the RTC cache. Whether the exclusive period also covers writing the copy is not decided (extended record, P24).
  - Meanwhile RTC requests get `DEVICE_BUSY` and RTM pauses. Monitoring resumes only after the whole exclusive operation, read-back included, has finished.
  - If re-initialization stops the use case (OQ-3), it must run again before its calibration can be read back. Restarting it between re-initialization and read-back, inside the exclusive operation, is Proposed.
  - Afterwards, the device baseline is the pushed copy. The database does not change.
  - The device adapter decides how to apply, so a device that can apply only the changes still fits. This is assumed, not discussed: the developer described apply as "usually" a full push and re-initialization.
- **The three states:**
  - the persisted graph is the project database, including pending edits;
  - the device baseline is the files last pushed or downloaded plus RTGM changes already applied, kept per session;
  - the pending modifications are the difference between the two, computed when the user applies.
- **Alternative.** Run each step as a separate queue entry: a SET could reach a module that is being removed, and the read-back could include other clients' SETs.

### ADR-16. Client protocol

- **Decision.**
  - REST for requests.
  - Plain WebSocket (RFC 6455) for events and live data, with documented message formats.
  - ARC provides a MATLAB helper.
- **Alternatives.**
  - Socket.IO: every client needs a library matching the server's protocol version, and binary frames carry more overhead.
  - Server-Sent Events for events: text only and one-way, so live data would still need a second technology.

### ADR-17. Threads

- **Decision.**
  - Each process runs one event loop.
  - QUTS and TCP traffic is asynchronous network I/O, and file writes use Node's background I/O threads.
  - My estimate is that CPU use at the representative load is a few percent of one core per target.
  - RTM processing and recording are self-contained stages. They move to a worker thread if a measurement shows the event loop falling behind; that much is agreed. The M2 threshold in §7.2 is Proposed.
- **Alternative.** Worker threads from the start: more code, with no measured need.

## 7. Cross-cutting concerns

Everything in this section is Proposed unless it restates an ADR. The only agreed measurement target is M1.

### 7.1 Logging, tracing and errors

- **Logging.**
  - Every process logs through `@arc/logger`, with its own service name (`device-discovery`, `device-session`) and its own instance ID.
  - Event names follow `<domain>.<operation>.<outcome>`, for example `device.session.connected`, `device.command.timed_out`, `device.process.crashed` and `rtm.recording.overrun`.
  - IDs are logged in hex next to a readable name.
  - Nothing is logged per packet; counters are used instead.
- **Tracing.** The IPC envelope carries `traceparent`, matching the distributed-observability HLD (Proposed).
- **Errors.** Client-facing errors are `IssueFact`s, added with the `add-issue` skill and mapped as in §5.5. Runtime errors are translated into issue codes in core.

### 7.2 Performance budgets and measurements

| # | Measurement | Target | Status |
|---|---|---|---|
| M1 | Latency ARC adds to RTM: from the communication adapter receiving a packet to the frame being sent, at the representative load with three targets | p95 ≤ 50 ms | Agreed (NFR-DC-01) |
| M2 | Event-loop delay and RTC response time in a device process running RTM, recording and two clients | p99 event-loop delay ≤ 10 ms; otherwise move RTM processing and recording to a worker thread | Proposed |
| M3 | M1, measured while the API opens a large file | The M1 target still holds; otherwise cap the worker pool's size or lower its priority (it uses all cores but one by default) | Proposed |
| M4 | Recording on a throttled disk | Stops with an error; file kept and marked incomplete; memory stays within the buffer | Proposed |
| M5 | RTC overhead ARC adds between the API and the adapter, excluding device time | p95 ≤ 20 ms | Proposed |

### 7.3 Security, configuration and platforms

- **Security.**
  - Loopback only, as in the desktop-distribution design.
  - Live-data tokens (§5.7), with the local access rules reused in device processes.
  - Adapters load only from the configured extension folders.
  - Adapters are trusted code: process isolation contains failures but is not a security sandbox.
  - Each device process has a memory limit.
- **Configuration.** Environment variables with defaults; S2 finalizes the names. They cover:
  - extension folders;
  - command timeout;
  - per-client queue limit;
  - client buffer length;
  - recording buffer length;
  - heartbeat interval;
  - the address device processes listen on for live data.
- **Data folder:**
  - `<data-root>/devices/transfers/<session>/` for downloaded and pushed files;
  - `<data-root>/recordings/<project>/<recording>/` for recordings;
  - `<data-root>/extensions/` for adapters the user installs;
  - `<runtime>/extensions/` for read-only adapters shipped with ARC.
- **Platforms.**
  - ARC runs on Windows, Linux and macOS. Each adapter declares its platforms: QDLC runs on Windows and Linux, and QUTS wherever QUTS is available.
  - Native addons use Node-API and are built for each OS and CPU, as `sqlite3` is today.
  - Each new process sets a process title: `arc-backend-device-discovery` and `arc-backend-device`.

## 8. Delivery and testing strategy

**Status: Proposed.** The delivery order follows the Proposed sections (§4). Some test scenarios assume behaviour that is not decided yet: specific HTTP statuses, heartbeat-based stopping, recovery when opening a device as a project fails part-way, and deleting targets with their project. Those scenarios change if the matching LLD decides differently.

### 8.1 Order of delivery

| Step | Section | What can be shown afterwards |
|---|---|---|
| 1 | S1 | An AI agent's edit appears in ARC UI without a manual refresh |
| 2 | S2 | Devices listed from a test adapter. Killing one device process leaves the other device process and the API running |
| 3 | S3 (TCP/IP and simulator) | Discover and connect to a simulator |
| 4 | S4 | Open a device as a new project, push a project to a target, start a simulator from a project |
| 5 | S5 | Tune on the simulator; disconnect while SETs are queued and see "not executed" and "outcome unknown" |
| 6 | S6 and the MATLAB helper | A live chart in ARC UI and in MATLAB; a slow client doesn't affect the other |
| 7 | S7 | Audio logging produces WAV files the moment logging stops |
| 8 | S8 | Insert a probe module, apply, and monitor it |
| 9 | S3 (QUTS, QDLC) | Real devices, after step 5. QDLC monitoring follows once QLC streams packets |

The first device slice (S2 and S3 with the simulator) fixes the runtime shape that every later section builds on.

### 8.2 Testing intent

| Scenario | Owning level |
|---|---|
| A device connects only without an edit session; DiffMerge and DiscoveryWizard are rejected while it is connected; RTC, RTM and RTGM require `synced` | Unit, core, fake ports |
| The `start-session` rejection while connected reaches the client with its status and issue code | E2E |
| RTC encoding and decoding against definitions, including ranges and alignment (test-driven) | Unit, core |
| The RTC cache is cleared by CKV and use-case events, SETs, apply and disconnect | Unit, core |
| Command queue: first come, first served across clients; per-client limit; `DEVICE_BUSY` during exclusive operations; disconnect gives "not executed" and "outcome unknown" | Unit, device-runtime |
| Registration reference counting, pause, resume and end (test-driven) | Unit, core |
| RTM packet parser and decoder, including packets that mix PCM and other parameters (test-driven) | Unit, core |
| Live delivery: a slow client loses the oldest data, or keeps only the latest values, and never delays other clients or recording | Unit, device-runtime |
| Recording overrun stops with an error and an "incomplete" marker; WAV headers are finalized and repairable | Unit, device-runtime |
| Open device as project: a failure after the project has opened leaves an ordinary project and reports the failed step; the target-record transaction rolls back on failure | Unit, core, fake ports |
| Target records are created and updated, and deleting a project deletes its targets (data integrity) | Integration, persistence |
| The entities changed by a command are read from `edit_actions` by `group_id`; nothing is published after a rollback | Integration, persistence |
| Process isolation, with real processes and test adapters: one device process crashes and the others keep running; the API exits and recordings close and device processes exit; a hung device process is stopped after missed heartbeats; a blocking adapter call doesn't stall the event loop | Integration, device-runtime |
| Each new endpoint's documented statuses (202, 409, 422, 429, 502, 503, 504); event and live-data WebSocket handshakes; an invalid token is rejected | E2E |
| RTGM rules (test-driven) | Unit, core |
| Wire values that clients depend on: issue codes, event types, the frame header | E2E or integration |

`@arc/device-runtime` needs its own Jest setup with unit and integration projects, like the existing packages. Measurements M1 to M5 are run as benchmarks, not as unit tests.

## 9. Deferred to LLD

| Section | Question | Proposed answer |
|---|---|---|
| S1 | Final event types and envelope fields; how a client re-reads state for each topic | Existing project reads, plus `GET /projects/{projectId}/targets` and `GET /devices` |
| S1 | How the bus learns a command has committed before reading `edit_actions` | Publish once the handler has returned success and no transaction is open. Rolled-back rows are gone by then |
| S2 | Do device-process logs go over IPC to the API, or straight into `logging.db`? | Over IPC: one writer and the existing query path. Fall back to a local file if the channel is closed |
| S2 | Extension folders and version compatibility | Shipped `<runtime>/extensions` and user `<data-root>/extensions`. Load only adapters whose manifest states the current SDK major version |
| S2 | Heartbeat interval, hang timeout, memory limit per device process | Configurable, with defaults set from M2 |
| S3 | Request correlation, the packet listener, file transfer and state events in `Connection`; the shape of `NOT_SUPPORTED` | The communication adapter pairs requests with their responses. `NOT_SUPPORTED` is a result status, not an exception |
| S3 | QDLC: binding (Node-API addon or FFI) and discovery (a small C++ addon using QLC's device discovery, or `qlc --devices`) | Node-API addon over the C API, with discovery via `qlc --devices` until QLC's C API lists devices |
| S3 | QUTS: how the Thrift client is generated and packaged | Depends on OQ-4 |
| S4 | Final paths and DTOs; what happens when opening a device as a project fails part-way | Keep the opened project and report the failed step (§5.8) |
| S4 | Removing the three `SESSION_MODE` values and re-reading `PROJECT_TYPE` | Remove the values; keep `PROJECT_TYPE` only as the project's origin |
| S5 | RTC request and response DTOs; when a GET may be answered from the cache; guidance on SET rate for sliders | Same DTOs as offline cal-data. GET reads the device unless the cached value is still valid. The UI sends at most one SET per parameter every 50 ms |
| S6 | Frame header layout, PCM sample formats, parameter frame format, buffer sizes, set of transforms | A fixed binary header (version, frame type, subscription ID, sequence, device timestamp, flags) followed by the payload. PCM keeps the device's sample format. Buffer sizes are set from M1 and M2. First transforms: resampling, channel selection, update-rate limit |
| S6 | Mapping a device's active GKV to the project's use case; checks at registration | Match the device's active GKV to the project use case with the same key-value set. Reject registration for modules that are not in an active use case |
| S7 | Recording folder layout, index and manifest format, retention and clean-up, where conversion jobs run | Conversion jobs run in the API's worker pool |
| S7 | Gaps and format changes in WAV files (OQ-5) | Start a new WAV file on a format change, and insert silence for gaps shorter than a configured length |
| S8 | RTGM rules in detail, how pending modifications are shown, what is read back within the affected use case (reading back the affected active use case is a requirement), how the three states appear in DTOs | Build the rules on the existing graph validation. Show pending modifications as the difference against the device baseline. Read back every calibrated module of the affected use case. Return device values next to project values, never merged |
| S5 | Commands already queued when an exclusive operation is requested (P23) | They run first; new commands are rejected from the moment the operation is accepted |
| S8 | Where the RTGM "device busy" period starts (P24) | When the apply request is accepted, so it also covers writing the copy |
| S1 | Switching from read state to live events without gaps (P25) | Subscribe first, then read a state that reports its sequence number, then apply only later events |
| S7 | Which bytes a recording stores (P26) | The packet as the device adapter hands it over |
| S3 | QLC's automatic recovery (P27) | Turn it off, or limit it to a short time |
| S4 | Hash reconnect details (P28) | Hash of the device's ACDB and workspace files, stored with the target record. A definitions import since the last sync blocks a hash reconnect |
| S4 | Session state when a download moves the device to a new project (P29) | Clear the cache; end registrations and subscriptions with events; stop running recordings, which stay labelled with the old project |
| S4 | Push after an edit session has started (P30) | Allow push only while the project has no edit session |

## 10. Risks and open questions

| # | Item | Owner | Blocking? |
|---|---|---|---|
| R1 | QLC has no packet streaming, device listing or arrival and removal through its C API (OQ-1). Until it does, there is no RTM or live notification over QDLC | Developer, with the QLC team | Only for QDLC monitoring |
| R2 | Which devices report a file hash (OQ-2). Devices without one must download on every connection; whether pushing instead is acceptable is assumed only (extended record, Q8) | Developer | No |
| R3 | Whether re-initializing during an RTGM apply keeps the use case running (OQ-3). If it doesn't, ARC must restart the use case after an apply | Developer | S8 only |
| R4 | QUTS operating-system support and Thrift interface distribution (OQ-4) | Developer | S3 (QUTS) only |
| R5 | CPU contention: the worker pool uses all cores but one, and could push M1 past its target. Measurement M3 checks this | Implementer | No |
| R6 | The Electron renderer's content security policy must allow `ws://127.0.0.1:*` for live-data sockets | UI team | S6 |
| R7 | The diag port is exclusive, so a QUTS service holding a device's port prevents QDLC from using it. The UI must explain this choice | Developer | No |
| R8 | Proprietary adapters with native code need builds for each OS and CPU | Adapter owners | No |
| R9 | Desktop distribution ADR-4 expected device services in `services.json`; ADR-02 chose child processes of the API instead | Developer, to confirm with the desktop-distribution owner | No |
| R10 | Where are the existing RTM packet parsers the developer mentioned (OQ-6)? This repository has none | Developer | S6 |
