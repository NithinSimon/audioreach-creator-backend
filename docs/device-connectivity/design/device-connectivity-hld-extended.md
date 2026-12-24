<!--
 Copyright (c) Qualcomm Technologies, Inc. and/or its subsidiaries.
 SPDX-License-Identifier: BSD-3-Clause
-->

# Device Connectivity: Extended HLD and Discussion Record

**Last updated:** 2026-12-24
**Status:** Draft. The high-level direction has been discussed and agreed with the developer. The developer has not yet chosen between review first and implementation.
**Companion documents:**
- [Requirements](../requirements/device-connectivity-requirements.md): numbered requirements (FR-DC-xx), invariants and open questions.
- [HLD](device-connectivity-hld.md): the same decisions in the repository's standard HLD template, as ADR-01 to ADR-17.

## 0. Read this first

### 0.1 What this document is for

This document records the device-connectivity design discussion between the developer and the design agent (role `arc-design-strong`, `design` skill) on 2026-12-23 and 2026-12-24.

It is written so that a new agent with no access to that conversation can continue it without misunderstandings. For every topic it records:
- the question;
- the options that were compared;
- what the developer decided, and in which words;
- what that implies;
- what was explicitly **not** decided.

Use this document to continue the discussion. The HLD summarizes the same decisions in the standard template. Its §5 contains interface and contract sketches; they are **examples, not decisions**.

### 0.2 Status labels

| Label | Meaning | What the next agent does |
|---|---|---|
| **AGREED** | The developer accepted it explicitly in the discussion | Build on it. Reopen it only if the developer asks, or if new facts contradict it, and then say so explicitly |
| **AGREED IN PRINCIPLE** | The concept was accepted; the details were not discussed | Keep the concept and discuss the details before writing them down as decided |
| **ASSUMED** | The agent stated it as an assumption and invited correction, and the developer did not contest it. It was never explicitly accepted | Use it as the working assumption. Confirm it with the developer before an LLD or code depends on it |
| **PROPOSED** | The agent suggested it; the developer has not discussed it | Treat it as a starting suggestion only. Discuss it before any LLD or code relies on it |
| **OPEN** | A question that needs an answer from someone (the owner is named) | Ask the owner; don't guess |

**How labels combine.** The label in a decision's heading applies to that decision's core choice, the option that was picked. Any point inside the decision that carries its own label (**ASSUMED**, **PROPOSED**, **AGREED IN PRINCIPLE**) or appears under "Not decided" keeps that label, even when the heading says AGREED.

### 0.3 Rules for continuing

- Only the developer's explicit acceptance makes something AGREED. Silence is not acceptance.
- Don't present PROPOSED items as decided. Section 7 lists them all, with the agent's current suggestion marked as an example.
- Don't propose a rejected option again unless there is new information. Section 6 lists the rejected options and the reasons.
- **This record decides the status of every detail.** The HLD and the requirements document were aligned with it on 2026-12-24, after a review of this document by an agent with no prior context. If one of them still states a detail more firmly than this record, the label here applies.
- Workflow, from `.ai/context/CLAUDE.md` and the `design` skill:
  - The developer chooses review first or implementation.
  - LLDs are written just in time, one per section.
  - Code is written by an implementation role (`arc-implement-balanced`, or `arc-implement-strong` for the first slice), never by the design role.
  - Git write operations need the developer's explicit permission.

### 0.4 The agreed architecture in one minute

```text
Clients (ARC UI, MATLAB helper, browser apps, AI tools)
  │ REST requests        │ WebSocket: events          │ WebSocket: live RTM data
  ▼                      ▼                            │ (one per watched target)
API process: @arc/api + @arc/core + runtime client     │
  - only process that touches the database             │
  - core: device use cases, RTC cache,                 │
    registrations, events, packet parsers/decoders     │
  │ Node IPC (control, events)                         │
  ▼                                                    ▼
Discovery process (one)       Device process (one per connected device or simulator)
  all enabled adapters          one device adapter + one communication adapter
  lists and groups devices      command queue, notifications, file transfer,
                                RTM parse/decode/record/deliver, live-data WebSocket
                                  │
                                  ▼
                        QUTS service · QLC library · TCP · simulator
```

- Each device process is isolated. Its crash affects neither other targets nor the API. All device processes end if the API exits.
- A project works with at most one device and one simulator. A device connects only while the project has no edit session. It becomes usable (synced) after a download, which opens a new project, or a push. Reconnecting with a matching file hash, where the device supports one, is agreed in principle (B2). A simulator is synced when ARC starts it from the project.
- RTC writes go only to the device. Saving them to the project is an explicit action.
- Live data goes from the device process straight to clients and never waits for the API. Recording never drops data silently.
- One event channel carries device events and project change events, such as an AI agent's edit appearing in ARC UI.

## 1. Where things stand

| Step | Status |
|---|---|
| Framing (scope, constraints, behaviour): questions Q1 to Q15 | Done, see §4.1 |
| Approach step A: packages and processes (A1, A2) | Done, see §4.2 |
| Approach step B: adapters, connections, communication (B1 to B4) | Done, see §4.3 |
| Approach step C: RTC, notifications, RTGM, events (C1 to C5) | Done, see §4.4 |
| Approach step D: RTM, recording, client protocol (D1 to D5) | Done, see §4.5 |
| Requirements document and HLD written | Done, 2026-12-24 |
| The developer's comment on the HLD | The template format may not convey all the ideas clearly, so this extended document was written. Undiscussed interfaces must not appear as finalized |
| Next decision | The developer chooses: review first, or start implementation |

**Next steps for an agent continuing this work:**
1. Ask the developer whether they want a review first or want to start implementation, if they haven't said yet.
2. If implementation: the developer picks the first section. The agent's suggestion is S1 (client events) or S2 (device runtime foundation); see §9, which is PROPOSED.
3. Before writing that section's LLD, discuss its PROPOSED items from §7 with the developer, in particular the interfaces and contracts.

## 2. The problem in brief

ARC's backend works offline only today: it opens ACDB and workspace files into a project, edits them and writes files back. It must also:
- Discover devices (mobile devices, Windows PCs, IoT devices, simulators and future families) through several mechanisms (QUTS, QDLC, TCP/IP and future ones).
- Connect to devices, check their services, and report which ARC capabilities work over the connection.
- Support real-time calibration (RTC): read and write calibration on the device.
- Support real-time monitoring (RTM): live data to clients, recording on the backend, and audio logging (WAV files).
- Receive device notifications: disconnection, CKV changes, use-case changes.
- Support real-time graph modification (RTGM): add probe or logging modules to a running use case.
- Serve several clients at once: ARC UI (Electron), MATLAB, browser apps, AI tools.

Scale: one to three connected targets, one of which may be a simulator. The main decision criteria are performance and maintainability. A simple design that meets the requirements is preferred to a sophisticated one.

The representative RTM load per target is 30 kHz PCM on three channels, in packets of about 20 ms, plus about 50 other monitored parameters. These figures are representative, not maximums. The agent estimated about 0.5 to 3 MB/s and up to about 2,500 parameter payloads per second per target, if every parameter updates every 20 ms. That estimate is **not measured**.

### 2.1 Requirements from the developer's original brief

The discussion did not revisit these points. They come from the developer's own brief, so they are **AGREED** as requirements; the requirements document numbers them:
- RTC reads and writes calibration for both **active and passive** use cases, and offers device-specific calibration operations (FR-DC-40, FR-DC-43).
- RTC must keep the order of SET operations a client sends to a device (FR-DC-45).
- A device disconnect while SETs are queued must be handled; C2 decided how.
- The RTM workflow: a use case is active on the device, the client picks a module in it, registers a known log code for it, and ARC configures monitoring on the device (FR-DC-60).
- RTM data may contain PCM, several channels, various sample rates and other parameters, sometimes in one packet (FR-DC-63).
- Live clients may lose data to keep up; recording must not intentionally drop data and must not depend on clients (FR-DC-65, FR-DC-70).
- The RTGM operations: add or remove modules in a running use case, change the connections needed, and set calibration for new modules. The RTGM constraints: no new subgraphs, the graph stays valid and executable, and support varies by device. Device values do not automatically overwrite database values. After apply, ARC reads back the calibration of the affected active use case (FR-DC-80 to FR-DC-85).
- ARC UI and MATLAB may work with the same device at the same time; no client needs its own device connection (FR-DC-90).
- Extensions: open-source and proprietary adapters installable independently, loaded without rebuilding ARC, and a failing optional extension must not stop ARC from starting (FR-DC-05 to FR-DC-07).
- Scale: one to three devices, one of which may be a simulator. The decision criteria are performance and maintainability.

## 3. Facts the design rests on

### 3.1 Existing code and documents (checked in the repository)

| Fact | Where | Why it matters |
|---|---|---|
| `@arc/runtime-host` starts and supervises the services listed in `services.json`. Today the list has one entry, the API. Its design (ADR-4) expected future real-time device services to be added there | `packages/runtime-host/`, `docs/desktop-distribution/design/desktop-distribution-design.md` | A2 starts device processes from the API instead (§4.2) |
| The API listens on loopback only, is per user, runs on a bundled Node 22, and uses native addons (`sqlite3`) built for each OS and CPU | Same design, `scripts/package-backend-runtime.mjs` | Shapes how native adapters are distributed |
| The API exits when its IPC channel to the runtime host closes | `packages/api/src/infrastructure-wrapper/runtime/host-channel.ts` | Device processes follow the same rule towards the API |
| Core already encodes and decodes calibration payloads with parameter definitions | `serializeParameterData` (`usecase-designer/shared/serialize-elements.ts`), `BinaryDataReader`, `BinaryDataWriter` | RTC and RTM decoding reuse them (D1) |
| Definitions say which tools may use a parameter and which log code a module uses: `toolPolicies` (`RTC`, `RTC_READONLY`, `RTM`), `rtmLogCode`, `rtmPlotType`. The workspace `rtc_config` holds per-processor `pidSize` and `rtcSize` | `domain/entities/definitions/...`, `configuration.ts` | RTC and RTM validation and encoding need project data, so they live in core |
| `SESSION_MODE` contains `SIMULATION`, `CONNECTED` and `DISCONNECTED`. No command lists them in its allowed modes, but `start-session` currently accepts them: the handler rejects only `READONLY` (lines 42–47), and the API DTO enum includes them. A project can have only one active edit session; `READONLY` is the implicit state when no session is active | `core/src/application/shared/change-vocabulary.ts`, `start-session.handler.ts`, `api/.../project/enums/session-mode.enum.ts` | Device and simulator can't be modelled as session modes (Q4, B2). Removing the three values narrows the `start-session` contract (P13) |
| `PROJECT_TYPE` is `OFFLINE` or `DEVICE`: the original idea was that offline and device were separate projects | `domain/entities/usecase-data/project/project.ts` | The developer allowed changing the project concept (Q4) |
| Files are opened with `UploadFileCommand(acdb: PathRef, awsp: PathRef)`, which takes paths on disk. The upload endpoint first writes the uploaded files to temporary files | `file-operations/upload-file/`, `project.controller.ts` | Files downloaded from a device can go through the same command |
| `DownloadFileQuery` generates ACDB and workspace files from a project | `file-operations/download-file/` | Reused for push, simulator start and the RTGM apply copy |
| The worker pool runs one task per request with a 30 s timeout. By default it uses all CPU cores but one, and at least one | `infrastructure/fs/src/workers/node-worker-pool.adapter.ts` | Not suited to streams. Its CPU use may compete with device processes (risk R5) |
| The API has no WebSocket or SSE support yet. It runs NestJS 11 on Express | `packages/api/package.json` | The WebSocket work is new |
| Clients identify a launch with the `X-ARC-Client-Instance-Id` header (a UUID) | `packages/api/src/decorators/client-instance-id.decorator.ts` | Events can name the client instance that caused them |
| `CommandHandlerDependencies` has an `// Event Bus` placeholder | `orchestration/cqrs/registries/command-handler-registry.ts` | A natural home for the event port (C5) |
| All `edit_actions` rows written by one request share a `group_id`. `CommandBus` sets it through `WriteContext` | `docs/apis/api-side-effects-response-pattern.md` (Accepted), `command-bus.ts` | Project change events can be derived from it (C5) |
| The side-effects pattern (Accepted) already gives the requesting client every entity its request affected | Same document | Other clients learn about changes through events (C5) |
| The `QueryHandler.handle` interface is typed as synchronous, but `QueryBus` awaits it | `cqrs/queries/query-handler.ts`, `query-bus.ts`, known issue 2 in `CLAUDE.md` | Asynchronous device queries work; the type should be fixed |
| Browser access rules (Origin and Host checks) live in `local-access-policy.ts` | `packages/api/src/infrastructure-wrapper/runtime/` | Device processes serving live data must apply the same rules |
| The distributed-observability HLD (status **Proposed**) expects trace context to cross worker, process and device boundaries | `docs/logging/design/distributed-observability-hld.md` | Messages between processes should carry trace context |
| The architecture overview's roadmap mentions multi-process device isolation and a `device-gateway` package. It is a roadmap, not a decision | `docs/project-architecture-overview.md` §10 | Treated as one input only |

### 3.2 QUTS (facts the developer gave)

- QUTS is a separate service (process). ARC talks to it with a Thrift client written in TypeScript.
- QUTS supports several devices, and other, non-ARC tools may also be connected to the same device through QUTS.
- For ARC, every ARC client goes through the backend. The backend keeps **one** QUTS connection per device.
- QUTS has its own method for discovering devices. The developer accepted that ARC's discovery process holds its own QUTS connection for discovery, and each connected device's process opens one more (Q15).
- Thread safety is unknown. That doesn't matter for QUTS, because a TypeScript Thrift client does asynchronous network I/O.

### 3.3 QDLC, which the repository calls QLC (read from the cloned repository)

The repository is `github.com/qualcomm/qcom-log-collector`. The developer cloned it to `.reference/qcom-log-collector`, which is untracked and must not be committed. Key files: `doc/C_API.md`, `doc/API-to-CLI-mapping.md` and `doc/USER_GUIDE.md`.

- **What it is.** QLC collects diag logs from Qualcomm devices over USB. It is written in C++, and also ships as the C shared library `DiagLoggerLib` for other languages. Platforms: Windows and Linux, not macOS.
- **One device per process.** The C API keeps one global logger, so a process can serve only one device. "Multiple QDLC instances" therefore means multiple processes. This fits one process per device (A2).
- **Lifecycle.** `qlc_start_logging(config)` discovers and opens the device by port name and writes logs to a file. It can wait up to 30 s for the device's handshake. `qlc_stop_logging()` tears everything down.
- **Commands.** `qlc_diag_logger_send_diag_command` sends a raw diag command and blocks until the response arrives (default timeout 2 s). It works only while logging is running.
- **Threading.** The library is thread-safe, but its documentation recommends calling it from one thread.
- **Gaps in the C API.**
  - No device listing.
  - No arrival or removal callbacks.
  - No live packet stream: packets the device sends on its own go into a `.diag` file.

  The C++ API (`DeviceDiscovery`) and the CLI command `qlc --devices` can list devices, and the C++ API has arrival and removal listeners. The developer said streaming will be added to QLC later.
- **Automatic recovery** after a disconnect is on by default (up to 120 s). The agent suggested turning it off so that ARC decides when a device counts as disconnected. That is **PROPOSED** and was not discussed (P27).
- **The diag port is exclusive:** no other diag tool, QUTS included, can use the same device at the same time.
- **What this means for ARC.** Over QDLC, ARC can send commands (RTC) today. Live monitoring and live device notifications over QDLC wait until QLC streams packets. QLC's blocking calls must run on a thread of their own inside the adapter (§4.3, B-extra).

## 4. Agreed decisions, in the order they were discussed

The IDs used in the conversation (Q1 to Q15, A1, A2, B1 to B4, C1 to C5, D1 to D5) are kept here. Section 10 maps them to the HLD's ADR numbers and to the requirement IDs.

### 4.1 Framing answers (Q1 to Q15)

| # | Question | Developer's answer (paraphrased) | Status and meaning |
|---|---|---|---|
| Q1 | What form do adapters take? | Agreed with the proposal. Nothing is planned in another language. QUTS uses Thrift and the client is written in TypeScript. If something ever has to be in another language, use the proposal | **AGREED.** Adapters are Node.js (ESM) packages. Native SDKs are wrapped as Node-API addons, which keep working across Node versions but must still be built for each OS and CPU. Code in another language runs behind a thin Node adapter that owns its helper process |
| Q2 | What do we know about the QUTS and QDLC SDKs? | See §3.2 and §3.3. Thread safety unknown for both. For QDLC, the backend may have to manage the lifecycle | **AGREED** as facts. The design must not rely on thread safety. Later, QLC's documentation turned out to say its C API is thread-safe, but it recommends calling it from one thread. The design calls each QLC instance from one thread anyway, so nothing changes |
| Q3 | Does an RTC SET change the project? | Only the device. The user can ask to save values to the offline database when needed. Querying the database every time is costly, so a cache would help, invalidated when the CKV changes, when updates change calibration data, when the GKV changes, and so on | **AGREED.** SET is device-only; saving to the project is explicit; a cache exists (detailed in Q13) |
| Q4 | How does a device session relate to a project? | One project, one device, plus possibly a simulator; never two real devices in one project. Edits are made on one target at a time (simulator or device), then pushed to the other. This is a new requirement: originally offline and device were separate projects. The project concept may be changed to satisfy it | **AGREED.** Device and simulator can be used together in one project. The existing project and session concepts may change |
| Q5 | Which failures must a device session survive? | "Everything should be isolated", i.e. option (a) | **AGREED.** A crash or hang in one device's adapter or SDK must not end other device sessions or the API. Whether sessions survive an API restart was settled in A2: they don't |
| Q6 | Can all streaming clients use WebSocket? | ARC can provide a MATLAB client if needed; any reasonable option for real-time updates is fine. "It is not useful for the user to see a change in the chart 2 seconds after he talks into the mic on the device." | **AGREED.** WebSocket, with an ARC-provided MATLAB helper. Low latency is a real requirement (Q14) |
| Addition | (raised by the developer) | When ARC connects to a device, it can download the device's AWSP and ACDB files and open them through the offline open-file flow. That gives ARC the definitions and other information. This was missing from the original brief | **AGREED.** Device definitions always come from a project in the database. ARC never queries definitions from the device |
| Q7 | Which project may a device be used with? | (a) Download the device's files as a new project: the most common way, as in the legacy app. (b) Push an existing project's files to the device: also needed, because users start offline from downloaded files, files from git, or their own changes, then push. (c) Automatically matching an existing project: not required | **AGREED.** A target becomes synced by download or push. The hash reconnect in Q8 is the only addition, and it is agreed in principle |
| Q8 | Can devices report a file hash? | Not always. A hash can be added, but old files on old devices don't support it, so those must be downloaded. The developer also asked: if only (a) and (b) are allowed, is a match check needed? | **AGREED:** no match check; download and push create the match themselves. **AGREED IN PRINCIPLE:** a hash lets ARC skip the download. The basis is the developer's own words: files with a hash need no download, old files without one must be downloaded. Applying that to "reconnect to the project last synced" is the agent's reading. What the hash covers and where it is stored are P28. **ASSUMED:** a device without a hash may also be pushed to instead of downloaded, because Q7 (b) applies to any device. The developer only said "download"; confirm |
| Q9 | Is a downloaded project a normal saved project? | Yes. "Device connected can be a state of that project, right?" | **AGREED.** The project keeps a record of its target. "Connected" is that target's live state, shown with the project |
| Q10 | Which edit modes allow a connected device? | Connect only when no changes are staged, so allow a device to connect only in read-only mode. About 90% of RTC use is in Tuning mode, where users set calibration and watch the effect. The other proposed rules are fine. Later confirmed: Designer mode for RTGM is correct | **AGREED.** See §5, items 1 and 2, for the exact rules |
| Q11 | Does a download always create a new project? | Yes, as proposed | **AGREED.** For a device without a project, one operation connects, downloads, opens the files as a new project and records the target. A download from a device that already has a project also opens a new project, which takes over the target; the earlier project keeps its data |
| Q12 | Must ARC enforce one target at a time for changes? | Yes, as proposed, meaning no enforcement | **AGREED.** Each change names its target. "One at a time" is a workflow the UI guides, not a backend lock |
| Q13 | What does the RTC cache hold? | Yes to the proposal | **AGREED.** One cache per device session, holding both the project data RTC needs (definitions, module instance IDs, payload layouts, project values for comparison) and the last-known device values |
| Q14 | Latency target? | "Sure" | **AGREED.** ARC adds at most 50 ms (p95) between receiving an RTM packet and sending it to clients, at the representative load with three targets. Buffering on the device and in QUTS is outside this budget |
| Q15 | Is it acceptable that discovery uses one QUTS connection and each device process another? | QUTS provides a method to discover devices, so yes | **AGREED** |

Scope assumptions the agent stated at the start and invited correction on. The developer did not contest them, so they are **ASSUMED**, not agreed:
- RTGM internals and adapter internals are designed only where they affect boundaries.
- Recording formats, resampling and RTGM diff rules go to LLDs.
- "Logs from the simulator and the device, for comparison" means each target's RTM data and recordings, labelled with their target.
- Adapters provide file download, file push and simulator start.
- ARC itself can start and stop use cases on a target whose adapter supports it (requirement FR-DC-30). The agent drew this from the DiffMerge scenario, where the developer said the simulator "can run some use cases" to confirm a merge. It is not confirmed whether ARC starts them or the user does it in the simulator itself.
- Clients share device sessions, and any client may send commands. These two are in fact **AGREED** elsewhere. Q2: every ARC client goes through the backend, which keeps one connection per device and must serve several clients on it. C1: commands from all clients run in arrival order. They are listed here only because they were first stated as assumptions.
- Clients run on the same machine as the backend; devices may be remote over TCP/IP.

### 4.2 Step A: components, packages and processes

#### A1. Where the code lives: AGREED (2026-12-23)

- **Question.** Should device connectivity follow the existing hexagon, be a separate subsystem, or be a mix?
- **Options discussed.**
  1. Existing structure only.
  2. A separate device subsystem with its own database reads.
  3. A hybrid split by what each part needs to know.
- **Decision:** option 3. Responsibilities:
  - **`@arc/core`** holds the device use cases that need project data: binding a project to its targets, RTC GET and SET with encoding, decoding and the cache, save to project, RTM registration and decode descriptions, recording control, RTGM validation, apply and read-back, reactions to device events, and the project change events added in C5. It also holds the packet parsers and decoders (D1). Core stays free of Node, NestJS and TypeORM.
  - **`@arc/device-sdk`** (new, published) holds only what adapter authors need: the adapter contracts, capability names, manifest format and SDK version. It is the only ARC package adapters depend on.
  - **`@arc/device-runtime`** (new, Node) holds adapter loading, discovery, connection lifecycle, the command queue, notification intake, the RTM pipeline, recording, file transfer, the live-data server, and the client the API uses to start and talk to device processes. It never touches the database.
  - **`@arc/api`** holds the REST endpoints and the WebSocket event gateway, and connects the core ports to their implementations.
  - **Adapters** are separate packages, loaded at runtime. ARC never imports them.
- **Developer's words.** "A1-3 looks ok, but I want to point out we can make changes to existing code to make it reusable easily. Also there is no strong compulsion to put everything in core, but if it can be done without affecting performance or creating unreadable code, then it is better to put it in core. Be pragmatic."
- **What this means.** Placement rule: logic with no framework dependency goes in core unless that costs performance or readability. Existing code may be refactored for reuse, for example:
  - the open-file flow for downloaded files;
  - file generation for push;
  - the codecs, exported through a separate core entry point so device processes don't load all of core;
  - the local access policy.
- **Not decided here.**
  - Final package names. `@arc/device-sdk` and `@arc/device-runtime` are the working names.
  - The name of the core entry point: `device-codecs` is the working name.
  - Where open-source adapters live in the repository.
  - How core types and SDK types are translated. The agent suggests that core defines its own types and the runtime translates.

#### A2. Processes and failure domains: AGREED (2026-12-23)

- **Question.** In-process, worker threads, separate processes, or a hybrid? And at what granularity?
- **Options discussed.**
  1. One shared device process, optionally with a worker thread per device. Rejected: a native crash still ends every session.
  2. One process per connected target, plus one discovery process, all children of the API.
  3. Like option 2, but run by a device-manager service under `@arc/runtime-host`, so sessions survive an API restart.

  Running device code inside the API process was ruled out by Q5.
- **Decision:** option 2.
  - Each connected device or simulator gets its own Node process. It loads only the adapters its session uses and owns:
    - its QUTS connection or QDLC instance;
    - its command queue;
    - its notifications;
    - its file transfers;
    - its RTM pipeline and recordings.
  - One discovery process loads every enabled adapter to find devices. If it crashes it restarts; an adapter that keeps crashing it is disabled and reported.
  - Adapters never load in the API process, so a broken extension cannot stop ARC from starting.
  - If the API exits, device processes see their IPC channel close. They finish their recordings, release their devices and exit.
  - **Device sessions end when the API restarts**, and clients reconnect.
- **Developer's words.** "A2 - 2."
- **What this means.**
  - Two to four extra Node processes for one to three targets, at tens of MB each.
  - A short start-up delay when connecting.
  - It departs from desktop distribution ADR-4, which expected device services in `services.json`; risk R9 asks the developer to confirm this with that design's owner.
  - Option 3 stays possible later, because the message format between processes doesn't depend on the transport.
- **Follow-up question from the developer, answered by B3.** If all RTM data went through the API, would the API get busy? For example, while it opens a large file for one project and another project's device is streaming. The agent's answer: yes, packets would be delayed, because opening large files and garbage collection keep the API's main thread busy. So live RTM data must not pass through the API's main thread.

### 4.3 Step B: adapters, connections and communication

#### B1. How device adapters and communication adapters fit together: AGREED (final form 2026-12-24)

This decision changed twice. Only the final form applies.
1. **First proposal (superseded):** pair adapters by matching the capabilities a device adapter needs against those a communication adapter offers.
   - The developer said which communication adapters a device adapter supports is known in advance, so it can be hard-coded. Automatic matching is not a decision to make from adapter features.
2. **Second proposal (superseded):** declared pairs, and each communication adapter publishes its own typed channel API.
   - The developer wants one common interface, so device adapter code does not need to worry about the communication adapter underneath and ARC stays easy to extend.
3. **Final decision:**
   - Each **device adapter declares** the communication adapters it supports. ARC offers a pair when both are installed and load.
   - **All communication adapters implement one common connection interface.** Device adapters use only that interface. In concept, the interface covers:
     - opening and closing;
     - connection state;
     - sending a command and receiving its response;
     - receiving packets the device sends on its own (monitoring data, notifications);
     - file transfer, where the mechanism has its own.
   - The developer's words: "not all adapters support all operations like file transfer. In that case implementation will return not_supported or something like that." **An operation a device or mechanism cannot perform returns "not supported"**, and the capabilities reported at connect show what is available.
   - Mechanism-specific details (TCP address, QUTS device ID, QDLC port name) stay inside the communication adapter. Discovery passes them along as data the device adapter does not interpret.

Who does what, in concept:
- **Communication adapters** discover endpoints on their mechanism and open one connection per device.
- **Device adapters**:
  - recognize their device family from what the communication adapter reports;
  - check the device services ARC needs;
  - report capabilities;
  - build device commands;
  - remove device-specific packet envelopes;
  - translate notifications into common event types.
- **Grouping.** Results for the same physical device found through several mechanisms are grouped by a device identity, such as a serial number. The user picks the device, then the mechanism.

**Not decided:**
- the method names and shapes of the common interface;
- the representation of "not supported";
- the discovery API;
- the manifest fields;
- the list of capability names;
- the list of event types.

See §7.

#### B-extra. Threads inside a device process: AGREED (2026-12-24)

- **The developer's question.** "Is one node instance enough to handle RTM, writing to file, giving to client app through socket and performing gets and sets? Will you have workers again?"
- **The agent's answer, which the developer accepted in D3.** One event loop per device process is enough for the representative load:
  - Network I/O and file writes don't block it; file writes run on Node's internal I/O threads.
  - ARC's own CPU work is estimated at a few percent of one core per target.
  - GET and SET take almost no CPU, and the device handles one command at a time anyway.
- **Correction after reading QLC.** Adapters must never block the event loop. QLC's calls block (up to 30 s to start, up to 2 s per command), so the QDLC adapter runs them on a background thread of its own. Every adapter method is asynchronous.
- **The developer's words in D3.** "If we are seeing it fall behind, then we can move to worker." RTM processing and recording are self-contained stages, so they can move to a worker thread if a measurement shows the event loop falling behind.

#### B2. Connection lifecycle and the project's targets: AGREED for the rules listed (2026-12-24)

Each rule below names the explicit answer it comes from. The developer never confirmed B2 as a block. The state names, the table design and the exact replacement of the old concepts are **PROPOSED** (§7, P12 and P13).

- **The developer's corrections to the first version.**
  - "Download, push should be done after device connection succeeds and the project is there, i.e. that also needs the link. Only discovery, where it lists all devices, can be done outside project context."
  - The developer described four usage scenarios:
    1. Offline only: open a file, make changes, download the files. This is today's behaviour.
    2. Diff/merge with another file. This opens a DiffMerge session, which is not supported while a device is connected. A simulator may run some use cases, only to confirm the merge before committing.
    3. Offline first: open a file, make changes, simulate, push to the device, then work with the device.
    4. Device only: connect to a discovered device directly and work only on that device.
- **Agreed rules**, each with the answer it comes from:
  - **Outside a project:** only discovery, which lists devices. *(The developer's B2 correction.)* There is one agreed exception: the device-first operation (Q11) connects and downloads before its new project exists, and creates that project as part of the same operation.
  - **Connecting** always happens for a project. *(B2 correction, Q7, Q11.)* There are two cases:
    - **For an existing project.** After connecting, the user syncs either way:
      - by **pushing** the project's files to the device (Q7 b);
      - by **downloading** the device's files, which opens a new project that takes over the device (Q7 a, Q11).

      Nothing has to be pushed before a download.
    - **For no project (device first).** One operation connects, downloads and creates the new project (Q11).
  - **Targets per project:** at most one real device and at most one simulator. A device belongs to one project at a time. *(Q4.)*
  - **Synced:** RTC, RTM and RTGM need it. *(Q7, Q8.)*
    - "Synced" means ARC knows which files the target is running. It does not mean the project and the target are identical now: tuning values and pending Designer edits may differ afterwards, and RTC "save to project" and RTGM apply exist to handle those differences.
    - A device target is synced after a download or a push in the current connection.
    - A simulator is synced when ARC starts it from the project.
    - On reconnect, a device that reports a file hash matching the one recorded at its last download or push counts as synced. This is **AGREED IN PRINCIPLE**, on the basis given in the Q8 row.
    - Devices without a hash must download again, in the developer's words. Pushing instead is **ASSUMED** to be allowed (Q8 row); confirm.
    - Not decided (P28): what the hash covers, and whether project changes committed since the last sync (for example a definitions import) should stop a hash reconnect.
  - **What the project stores for each target:** the project records the target, and "connected" is shown as the target's state. *(Q9.)* Storing the device identity, last sync time and file hash is **ASSUMED**. It follows from the hash rule, but its details were not confirmed.
  - **After an API restart,** every target shows disconnected. *(A2: sessions end when the API restarts.)*
  - **Simulator:** started from the project's current state, including uncommitted changes, and allowed in any mode. In DiffMerge it is used only to confirm the merge. *(Q10, "OK with other items"; §5, item 2.)*
  - **Modes:** see §5, item 1. *(Q10.)*
  - **Old concepts are replaced** *(Q4: "we can change the entire project concepts")*:
    - The `SIMULATION`, `CONNECTED` and `DISCONNECTED` session modes are not used for connectivity; target state replaces them. No command allows these modes, but `start-session` currently accepts them (§3.1).
    - `PROJECT_TYPE` (`OFFLINE` or `DEVICE`) no longer decides whether a project can connect.

    The edit-session modes stay. Exactly what happens to the old values (removed, or kept as the project's origin) is P13.
- **AGREED (Q9):** a target record is stored. **Not decided:**
  - the table design;
  - the exact state names;
  - timeouts;
  - a grace period for brief cable drops;
  - clean-up after failures;
  - REST paths.

#### B3. Where live RTM data flows: AGREED (2026-12-23), with conditions

- **Options discussed.**
  1. Relay through the API: rejected, because of the developer's concern about the API being busy.
  2. Directly from each device process.
  3. One shared stream gateway, either a process or a worker thread in the API.
- **Decision:** option 2.
  - Each device process serves its live data on its own local WebSocket.
  - When a client subscribes through the API, the API returns that address and a short-lived access token.
  - The client opens one data connection per target it watches; all its subscriptions on that target share the connection.
  - The device process must apply the same browser access rules as the API.
- **The developer's condition.** "B3 is fine, provided the client can connect to the device process easily enough." The agent's answer:
  - The subscription response contains a ready-to-use address.
  - The ARC UI code and the MATLAB helper hide the second connection; a browser app just opens the URL it was given.
  - If a device process ends, clients get a target-state event. Device processes are never restarted automatically; their registrations end (C2, D4). Once the user connects the target again, clients subscribe again and get a new address. *(Corrected on 2026-12-24: an earlier explanation in the discussion said clients "reconnect" after a device process "restarts", which wrongly suggested automatic restart.)*
- **The developer's question about other machines.** Can this be extended later, once the gaps are filled (authentication, TLS, listening beyond loopback)? The agent's answer: **yes**, and only the edges change.
  - **Devices reachable over the network** (TCP/IP, or a QUTS service on another machine if QUTS allows that) need no design change, only adapter configuration.
  - **A client on another machine than the backend** needs the deferred remote work. For live data, either expose each device process's port with TLS and the same token check, or put a gateway in front. Clients don't change, because they always use the address the API returns.
  - **A device plugged into a machine without the backend** needs ARC's device runtime on that machine. That is a separate feature and is not designed.
- **What is agreed and what is assumed about access.** It is **AGREED**, as part of the option the developer accepted, that the API issues a short-lived token with the address, and that the device process applies the API's access rules, which includes checking the token. Two recommendations for remote readiness are **ASSUMED**, because the developer did not respond to them:
  - build the returned data address from configuration, never a fixed `127.0.0.1`;
  - treat the token as a real credential that would still be adequate once clients are remote, not merely a hard-to-guess URL. That the device process checks the token is already agreed, above.
- **Not decided:**
  - token rules, such as single use, expiry time and the status code for a refused token;
  - the URL layout;
  - the frame format.

  See §7.

#### B4. Messages between the API and device processes: AGREED (2026-12-24)

- **Decision.** Node's built-in parent–child channel (`child_process.fork`), using `serialization: 'advanced'` so binary payloads need no base64.
- **The rejected alternative.** A local socket per process, needed only if device processes had to outlive the API, which A2 ruled out.
- **Developer's words.** "B4 -> node's is fine."
- **What this means.**
  - Large data never uses this channel: files go through the data folder, and live data goes through B3.
  - Command results and device events share the channel, so they arrive in device order.
- **Not decided:**
  - the message format, the agent's suggestion being requests, responses, events and heartbeats with correlation IDs and trace context;
  - validation;
  - heartbeat and hang detection;
  - where device-process logs go.

  See §7.

### 4.4 Step C: RTC ordering, notifications, RTGM and events

#### C1. Where device commands are queued: AGREED (2026-12-24)

- **Options discussed.**
  1. One queue per device, first come, first served.
  2. One queue per client, served in turn.
  3. Priority lanes, such as reads before writes.
- **Decision:** option 1.
  - Each device process runs every device command one at a time, in arrival order, across all clients: GET, SET, RTGM apply, file transfer and monitoring set-up.
  - Each client has a limit on queued commands.
  - A client's own commands keep their order when the client waits for each response before sending the next; HTTP doesn't order requests sent in parallel.
  - The backend doesn't merge repeated SETs, for example while a slider is dragged; the UI limits how often it sends them.
  - Other devices, the API and RTM data stay responsive while a command runs.
- **Refinement: AGREED (2026-12-24).** While an exclusive operation runs (download, push or RTGM apply), new commands for that device are **rejected immediately as "device busy"** instead of waiting in the queue, because the device's state changes underneath them.
- **Not decided:**
  - the per-client limit;
  - command timeouts;
  - status codes;
  - the slider send rate;
  - **P23:** what happens to commands already queued when an exclusive operation is requested. Example only: they run first, in order, and new commands are rejected from the moment the exclusive operation is accepted.

#### C2. A device disconnects while commands are queued: AGREED (2026-12-24)

- **Options discussed.**
  1. Fail them immediately.
  2. Hold them and replay after reconnecting. Rejected: unsafe after a reboot or a re-sync.
- **Decision:** option 1.
  - Queued commands fail as "not executed".
  - The command that was running fails as "outcome unknown", because the device may have applied it.
  - Nothing runs after reconnecting.
  - Clients get a disconnect event, the session's RTC cache is cleared, and the target shows disconnected.
  - These errors become issue codes through the `add-issue` skill when they are implemented.

#### C3. How device notifications reach ARC components and clients: delivery rules AGREED, routing AGREED IN PRINCIPLE (2026-12-24)

- **Options discussed.**
  1. Common event types, handled by core first, then pushed to clients.
  2. Device processes push events straight to clients. Rejected: clients could see an event before core has reacted to it.
- **Decision:** option 1.
  - The device adapter turns device-specific notifications into common event types.
  - The device process sends them to the API over IPC, in device order.
  - Core reacts first: it updates the cache, registrations and target state.
  - The API then pushes the event to subscribed clients over the event WebSocket.
- **Delivery rules.**
  - Events are sent live and not replayed.
  - When a client connects or reconnects, it reads the current state, then applies events.
  - Events carry sequence numbers, so a client can detect a gap and re-read.
- **Status, precisely.**
  - The **delivery rules** above are **AGREED**: they were restated in C5, and the developer explicitly agreed C5.
  - The **routing** (adapter translates, core reacts first, then the push to clients) is **AGREED IN PRINCIPLE**. The developer never wrote "C3 agree", but asked to reuse this mechanism, which presupposes it. Confirm it at the start of the S1 LLD.
- **Not decided (P25):** how a client switches without gaps from reading the current state to applying events. Example only: subscribe first, then read a state that reports the sequence number it reflects, then apply only later events.

#### C4. RTGM apply and RTC: AGREED (2026-12-24)

- **Options discussed.**
  1. The whole apply as one uninterrupted device operation.
  2. Each step as a separate queue entry. Rejected: a SET could reach a module that is being removed.
- **Decision:** option 1.
- **Developer's words.** "Agree. RTGM apply is usually pushing the latest file (a copy created from the latest offline data) to the device and then re-initializing it. So nothing can run at that time."
- **What this means.**
  1. ARC first checks the RTGM rules:
     - no new subgraphs;
     - a valid graph;
     - a use case that can still run;
     - support from the device.
  2. ARC writes a copy of the project's latest data, **including uncommitted Designer edits**, using the existing file generation.
  3. **One exclusive operation** in the device process: push the copy, re-initialize the device, then read back the actual calibration of the affected use case into the RTC cache.
     - If re-initialization stops the use case (OQ-3), it has to be running again before its calibration can be read back. The agent's suggestion, which is **PROPOSED**, is that restarting it is part of the exclusive operation, between re-initialization and read-back.
     - The read-back is inside the exclusive operation. That is **AGREED**: the option the developer accepted said no client SET can land between the graph change and the read-back.
     - Reading back the affected active use case comes from the developer's original brief, so it is a requirement.
     - Until the read-back has finished: other commands get "device busy" (C1 refinement), RTM pauses (D4), and recordings mark a gap.
  4. Monitoring resumes only after the whole exclusive operation, including the read-back, has finished. Registrations whose module still exists resume; the others end (D4). Clients receive events.
  5. The project database doesn't change; Designer edits stay pending until the user commits them.
  6. The device's baseline becomes the pushed copy.

  The device adapter decides how to apply, so a device that can apply only the changes would still fit. This is **ASSUMED**: the developer said apply is "usually" a full push and re-initialization; the rest is the agent's reading.
- **Not decided (P24):** where the "device busy" period starts.
  - It could start when the apply request is accepted, so it also covers writing the copy and no SET can land between writing the copy and pushing it.
  - Or it could start only when the push begins.

  The agent leans to the first, but it was not discussed.
- **Three states**, a requirement:
  - the **persisted graph** is the project database, including pending edits;
  - the **device baseline** is the files last pushed or downloaded, plus RTGM changes already applied, kept per session;
  - the **pending modifications** are the difference between the two, computed when the user applies.
- **Editing** the graph (RTGM stage 1) never touches the device, so RTC on modules already running continues while the user edits.
- **OPEN:** does re-initialization keep the running use case active (OQ-3)?

#### C5. Reusing the event channel for project changes: AGREED (2026-12-24)

- **The developer's request.** "Can we reuse this event mechanism to publish offline events to other clients as well? For example, an AI agent added a new subgraph in a project; an event is published to ARC UI, which can then refresh and show the new subgraph."
- **Options discussed.**
  1. Generate the events from `edit_actions`.
  2. Each handler publishes its own events.
  3. One general "project changed" event.
- **Decision:** option 1.
  - After a command's transaction commits, core publishes one event listing the entities that command changed, read from the `edit_actions` rows that share its `group_id`.
  - Opening a file, committing, discarding, and starting or ending a session publish their own events.
  - Events carry references only: entity type, systemId and change type. Clients re-read what they display.
  - Project change events are published only after commit; work that is rolled back publishes nothing. This rule is for project change events only. Device events and operation progress do not come from a project transaction and are published as they happen.
  - The API adds the originating client instance from the request context, so the client that made the change can ignore its own event; its response already listed the side effects.
  - Device events and project events use one channel.
- **What this means.** This is a new cross-cutting mechanism that is useful beyond devices, and it can ship before device support. If more features adopt it, its definition may move to a framework document of its own.
- **Not decided:**
  - the envelope fields;
  - the topic names;
  - the list of event types;
  - how the bus learns that a command has committed;
  - whether deleting a project publishes an event.

### 4.5 Step D: RTM pipeline, recording and client protocol

#### D1. Where monitoring data is parsed and decoded: AGREED (2026-12-24)

- **Options discussed.**
  1. In the device process, using core's decoder.
  2. In each client. Rejected: every client type would need its own decoder.
- **Decision:** option 1.
  - When a client registers, core builds a decode description from the project's definitions and sends it to the device process.
  - The device process decodes with core's code, imported through a separate core entry point.
  - PCM stays as binary sample arrays; ARC only splits it into channels.
- **Developer's addition.** "There are parsers that parse RTM packets as well. We can keep those also in the core package."
- **Layering.** This is **ASSUMED**: the agent stated it in reply and the developer did not contest it.
  - the communication adapter removes the transport framing;
  - the device adapter removes the device envelope;
  - core's RTM packet parser and parameter decoder handle the rest.
- **OPEN (OQ-6):** where are the existing RTM packet parsers the developer mentioned? No RTM packet parser exists in this repository today.

#### D2. Live delivery to clients: AGREED (2026-12-24)

- **Decision.**
  - Each client has its own bounded buffer per target. About 250 ms of data is the starting default and can be tuned.
  - When the buffer is full, ARC drops the oldest PCM frames and keeps only the latest value of other parameters. The client receives a "dropped" marker.
  - Delivery never waits for a client, so a slow client affects neither other clients nor recording.
  - Transforms run once per distinct client setting, and clients with the same setting share the result: resampling, channel selection and update-rate limits.
  - Frames are batched to each client's update rate, for example 30 per second for a chart.
- **Developer's words.** "D2 -> fine."

#### D3. Recording and audio logging: AGREED (2026-12-24)

- **Normal recording.**
  - Recording taps the stream after parsing, before decoding and before live delivery. Here "parsing" means core's packet parser identifying each packet's log code and module, which the index needs. That the recording stores packets unmodified ("exactly as received") is **AGREED**. Which bytes that means is **not decided** (P26): the packet as the device adapter hands it over, which is the agent's suggestion, or the raw transport bytes. The HLD's diagram and flow F4 were corrected on 2026-12-24 to show this order.
  - It writes the raw packets as received, plus an index: time, log code, module and the decode description used.
  - Recordings belong to the backend. They continue if the client that started them disconnects, and stop when asked, at a configured duration or size limit, or on disconnection.
  - Disk writes go through a bounded buffer of several seconds. If the disk falls behind for longer, or fills up, the recording stops with an error, and the file is kept and marked incomplete. ARC never drops data silently and never lets memory grow without limit.
  - Each recording names its target, so simulator and device recordings can be compared.
- **Audio logging.** The developer said audio logging must provide WAV files for a session, and asked whether to convert later or use a worker. Options discussed:
  1. Write WAV during recording.
  2. Convert automatically when recording stops.
  3. Convert on request.

  **Decision:** option 1.
  - The device process writes WAV files while recording, using the same buffer and the same "stop with an error, never drop silently" rule.
  - The files are ready the moment logging stops. Headers are finalized at stop. After a crash, a WAV header can be rewritten from the file's own length, so repair needs no raw packets. *(Corrected on 2026-12-24: the discussion said "repaired from the index".)*
  - The raw packets are kept by default. Making them optional for long audio sessions is **PROPOSED**; it was mentioned but not decided.
  - CSV and MATLAB conversions run on request.
- **Developer's words.** "Looks fine. Like you said, if we see it fall behind, we can move it to a worker."
- **OPEN (OQ-5):** how gaps and format changes appear in WAV files.
- **Not decided:** the folder layout, the index format, retention and clean-up, and where conversion jobs run.

#### D4. Monitoring registrations when use cases change: AGREED (2026-12-24)

- **Options discussed.**
  1. Pause and resume automatically.
  2. End, and let clients register again.
- **Decision:** option 1.
  - A registration is shared by every client subscription and recording that uses it. Core counts its users.
  - Monitoring on the device is turned on for the first user and off after the last.
  - A registration pauses when its use case stops, or while an RTGM apply re-initializes the device, and resumes automatically when the module is active again. During an RTGM apply it resumes only after the whole exclusive operation, read-back included, has finished (C4). Recordings mark the gap.
  - It ends if the module no longer exists, or the target disconnects.
  - A client's subscriptions end when the client's event connection closes.
- **Developer's words.** "D4 - fine with 1."

#### D5. Client protocol: AGREED (2026-12-24)

- **Options discussed.**
  1. REST plus plain WebSocket.
  2. Socket.IO.
  3. Server-Sent Events for events.
- **Decision:** option 1.
  - REST for requests.
  - One plain WebSocket per client for events.
  - One plain WebSocket per client per watched target for live data (B3).
  - Long operations return an operation ID and report progress as events. That is **AGREED**. The HTTP status for starting one (202) and a status endpoint for polling are **PROPOSED** (P7).
  - PCM is never sent as JSON.
  - ARC provides a MATLAB helper.
- **The developer's question.** If MATLAB needs a client anyway, why not Socket.IO? The agent's answer:
  - "Awkward" was too strong; MATLAB could use Socket.IO through a Java or Python client.
  - Socket.IO is its own protocol on top of WebSocket. Clients must match the server's protocol version, and a major upgrade can force every client to upgrade together.
  - Binary data costs extra framing in Socket.IO.
  - Plain WebSocket is a standard (RFC 6455). Every language and tool can use it without extra libraries, which keeps ARC open to third-party clients and AI tools.
  - Socket.IO's extras (reconnection, rooms, acknowledgements) are small for ARC to provide itself.
- **Developer's words.** "Fine, let's use plain socket."
- **Not decided:**
  - message formats;
  - the event endpoint path;
  - how a client identifies itself on the socket; browsers can't set custom headers on a WebSocket, so the agent suggests the client's first message;
  - frame layout.

## 5. Things that are easy to misread

1. **"Read-only" means the project has no active edit session.** `READONLY` is not a mode you start; it is the state when no session is active. A device can connect only then, so nothing is staged or pending at connect time. After connecting:
   - users start **Tuning** (about 90% of RTC use) or **Designer** (RTGM edits);
   - **DiffMerge** and **DiscoveryWizard** cannot start while a device is connected.
2. **The simulator is different.**
   - It may run in any mode.
   - It starts from the project's current state, including uncommitted changes, which is needed to check a merge before committing.
   - In DiffMerge it is used **only** to confirm the merge result: running use cases, reading values and monitoring. SET, push and apply are not allowed there.
3. **Which data each operation sends.** A push made while the project still has no edit session sends committed data. Whether a push is allowed once a Tuning or Designer session has started after connecting, and which data it would send, is **not decided** (P30). An RTGM apply sends a copy of the latest data, including uncommitted Designer edits. A simulator start uses the current state, including uncommitted changes. None of these changes the project database.
4. **A download always opens a new project.** It never refreshes an existing project in place, and the earlier project keeps its data.
5. **An RTC SET never writes to the project database.** Saving to the project is a separate, explicit user action that uses the existing Tuning-mode commands.
6. **"One target at a time" is a UI workflow, not a backend lock.** Each change names its target.
7. **QUTS: "a single connection to the device"** means one device connection per device. The discovery process's own QUTS connection is for listing devices; the developer confirmed that QUTS has a discovery method.
8. **QDLC today supports commands only.** No live monitoring or live notifications until QLC streams packets. Its calls block, so they run on the adapter's own thread. The diag port is exclusive, so QUTS and QDLC can't use the same device at once.
9. **Device sessions end when the API restarts.** The developer accepted this with A2 option 2. Q5's "everything isolated" means failures in one target don't affect other targets or the API; it doesn't mean surviving an API restart.
10. **Live RTM data never passes through the API's main thread.** Subscriptions, RTC commands and events do go through the API.
11. **RTGM apply is a push of a full copy followed by a re-initialization**, during which nothing else runs on that device. It is not a sequence of small graph commands, although an adapter may implement it differently if its device supports that.
12. **Worker threads are not part of the design by default.** They come in only if a measurement shows the event loop falling behind. Blocking native calls inside adapters are the exception: they always run on their own thread.
13. **The HLD's §5 interface sketches and status-code table are examples.** They were never discussed (§7).
14. **"Synced" does not mean identical.** It means ARC knows which files the target is running (downloaded, pushed, or the simulator was started from them). Tuning values and pending Designer edits may legitimately differ afterwards.
15. **Device processes are not restarted automatically.** If one crashes, its session ends, its registrations end and clients get an event. The user connects again. Only the discovery process restarts by itself.
16. **Recording sits before decoding.** Core's parser identifies each packet for the index, the unmodified packet is recorded, and only then is it decoded for live delivery. A decoding bug therefore never spoils a recording.
17. **An event without an originating client is normal.** Device events, such as a CKV change on the device, have no client instance. Only events caused by a client request carry one.

## 6. Rejected options

Don't propose these again without new information.

| Option | Discussed in | Why it was rejected | Could it come back? |
|---|---|---|---|
| Device code inside the API process | Q5, A2 | No isolation | No |
| One shared device process, optionally with worker threads per device | A2 | A native crash ends every session | No |
| Device-manager service under the runtime host, so sessions survive API restarts | A2 option 3 | Reconnecting and rebuilding state after every API restart; little benefit | Yes, if API restarts prove disruptive |
| All code in the existing structure (adapters in workspace infrastructure packages) | A1 | Adapters would build against private core; runtime concerns would sit next to REST code | No |
| Separate device subsystem with its own database reads | A1 | Second database reader, duplicated codecs, project data outside CQRS | No |
| Pairing adapters by matching capabilities | B1 | The developer: supported pairs are known in advance | No |
| Per-mechanism channel APIs used directly by device adapters | B1 | The developer wants one common interface | No |
| Automatically matching an existing project with a device | Q7 | Not required | No |
| A match check on every connection | Q8 | Download and push create the match themselves | No |
| Modelling device and simulator as edit-session modes | Q4, B2 | One session per project would stop both running at once | No |
| Writing each RTC SET to the project as well | Q3 | The developer: device only, with an explicit save | No |
| Enforcing one target at a time | Q12 | Not needed; the UI guides the workflow | Only if the developer asks |
| Relaying live RTM data through the API | B3 | The API's main thread is sometimes busy | No |
| One shared stream gateway (process or API worker thread) | B3 | Extra hop; one thread and one point of failure for all targets' live data | Possibly, as the gateway in front of device processes for remote clients |
| Local sockets between the API and device processes | B4 | Needed only if processes outlive the API | With A2 option 3 |
| Per-client queues served in turn; priority lanes | C1 | Break arrival order; reads could overtake writes | No |
| Holding and replaying commands after a disconnect | C2 | Unsafe after a reboot or re-sync | No |
| Device processes pushing events straight to clients | C3 | Clients could see events before core has reacted | No |
| RTGM apply as separate queue entries | C4 | A SET could hit a module being removed; the read-back could include other clients' SETs | No |
| Explicit events in every handler; one general "project changed" event | C5 | Many changes and easy to miss one; clients reload too much | No |
| Decoding in each client | D1 | Every client type would need its own decoder | No |
| Recording decoded data only, or raw and decoded always | D3 | CPU cost during capture; a decoding bug spoils the only copy; twice the writing | No |
| Converting audio logging to WAV when logging stops, or on request | D3 | The user waits | No |
| Ending registrations when the use case stops | D4 | Every client must register again, and recordings stop | No |
| Socket.IO; Server-Sent Events | D5 | Version-coupled clients and heavier binary framing; SSE would add a second technology | No |

## 7. Not yet discussed (PROPOSED: discuss before relying on them)

The HLD contains concrete suggestions for these, and so do the "Deferred to LLD" tables. **None of them is agreed.** The "current suggestion" column is an example to start the discussion, nothing more. Each item belongs to the section whose LLD needs it (§9). **The developer decides every P item**, while that LLD is being discussed. Items that need someone else's input are in §8, with their owners.

| # | Topic | What has to be decided | Current suggestion (example only) | Needed by |
|---|---|---|---|---|
| P1 | Core ports | How many ports there are between core and the device runtime, what operations they offer, and how device commands are expressed | One port offering roughly: list devices, connect, disconnect, run a queued command, run an exclusive operation, change monitoring, grant live-data access, control recordings, and listen to events. A separate port for publishing client events. Commands expressed as semantic operations ("get these parameters of this module instance") with payloads already encoded by core | S1, S2 |
| P2 | Adapter SDK shapes | Method names and shapes of the common connection interface, the device adapter, discovery, and the "not supported" result | A connection that can send a command and await its response, report packets the device sends on its own, report state changes, transfer a file (or answer "not supported") and close. A device adapter that recognizes an endpoint and attaches to a connection, after which it offers its capabilities and device operations | S3 |
| P3 | Adapter manifest and versioning | Manifest fields; how compatibility is checked; where extensions are installed | Fields: id, kind, version, SDK major version, platforms, entry module, plus supported communication adapters for device adapters. Load only adapters with a matching SDK major version. Folders: shipped `<runtime>/extensions` and user-installed `<data-root>/extensions` | S2, S3 |
| P4 | Messages between processes | Message kinds and fields, validation, heartbeats and hang detection, per-process memory limit | Requests and responses with correlation IDs, events with sequence numbers, heartbeats, and trace context. `zod` validation on both ends. The supervisor stops a process that misses heartbeats | S2 |
| P5 | Logs from device processes | Do they go to the API over IPC, or straight into `logging.db`? Service names | Over IPC to the API, which keeps one writer. Service names `device-discovery` and `device-session`. No logging per packet | S2 |
| P6 | Configuration and data folders | Environment variable names and defaults; folder layout | Variables for extension folders, command timeout, per-client queue limit, buffer lengths, heartbeat interval and live-data listen address. Folders under `<data-root>/devices/transfers/...` and `<data-root>/recordings/<project>/<recording>/` | S2, S4, S7 |
| P7 | REST resources | Paths, DTOs, and the HTTP side of long operations. That long operations return an operation ID and report progress as events is already AGREED (D5) | Targets under `/projects/{projectId}/targets`; device-first operation under `/devices/{deviceId}/open-as-project`; RTC under the target, reusing the offline cal-data DTOs and their 200 and 207 results; long operations answer 202, with `GET /operations/{id}` for polling | S4 to S8 |
| P8 | Status codes and issue codes | HTTP status and issue code for every device failure | 409 not synced or not connected; 503 with `Retry-After` for "device busy"; 429 for a full client queue; 409 "not executed"; 502 "outcome unknown"; 504 timeout; 502 device rejected the command; 422 not supported; 400 for `start-session` while a device is connected (matching today's "session already active"). Issue codes added through `add-issue` | S4, S5 |
| P9 | Event channel details | Endpoint path, how a client identifies itself, topic names, envelope fields, event type names | `/arc-api/v1/events`; the first message carries the client instance ID; topics `devices`, `project:{id}` and `target:{id}`; envelope with topic, sequence, type, time, origin client and data; event types such as `target.state_changed`, `device.ckv_changed`, `project.entities_changed` | S1 |
| P10 | Detecting commit for project events | How the bus knows a command committed before it reads `edit_actions` | Publish after the handler returns success with no open transaction; rolled-back rows are gone by then | S1 |
| P11 | Live-data channel details | URL layout, token rules, frame layout, PCM sample formats, parameter frame format | Single-use token that expires if unused (30 s); refused tokens get 403 at the handshake. Binary frame header with version, frame type, subscription ID, sequence, device timestamp and flags. PCM in the device's own sample format; parameter values as compact JSON or binary | S6 |
| P12 | Target table and states | Columns, state names, rules for clean-up | One table with project, kind, device identity, last communication adapter, last sync time and kind, and file hash | S4 |
| P13 | Session-mode and project-type changes | Exactly how the three `SESSION_MODE` values are removed (core, persistence schema, API DTO), and what `PROJECT_TYPE` becomes | Remove the values; keep `PROJECT_TYPE` only as the project's origin | S4 |
| P14 | Opening a device as a project fails part-way | What the client sees, and what remains | Keep the opened project as an ordinary project and report which step failed | S4 |
| P15 | RTC details | GET served from the cache or the device; SET rate guidance; DTOs | GET reads the device unless the cached value is still valid; the UI sends at most one SET per parameter every 50 ms | S5 |
| P16 | Registration details | Matching the device's active GKV to the project's use case; checks at registration | Match on the key-value set; reject modules that are not in an active use case | S6 |
| P17 | Recording details | Folder layout, index format, retention, whether recordings have database rows, where conversions run | Files with their own index, no database table; conversions in the API's worker pool | S7 |
| P18 | RTGM details | The rules in detail, how pending modifications are shown, how the three states appear in DTOs, and what exactly is read back within the affected use case. Reading back the affected active use case is already a requirement (C4) | Build on the existing graph validation; show the difference against the device baseline; read back every calibrated module of the affected use case; return device values next to project values | S8 |
| P19 | Measurement targets other than M1 | Thresholds for event-loop delay (M2), the large-file-open test (M3), disk throttling (M4) and RTC overhead (M5) | M2: p99 event-loop delay ≤ 10 ms. M5: p95 ≤ 20 ms. M3: the 50 ms target still holds while the API opens a large file. M4: stop with an error, memory bounded | S2, S5, S6, S7 |
| P20 | Sections and delivery order | How the work is cut into sections and in which order | See §9 | Before implementation |
| P21 | Process titles and minor conventions | Names shown in the OS process list | `arc-backend-device-discovery`, `arc-backend-device` | S2 |
| P22 | MATLAB helper scope | What the helper offers, and where it lives | A small MATLAB package, in its own repository, that wraps the REST calls and both WebSockets: connect, subscribe, and receive live data as MATLAB arrays | S6 |
| P23 | Commands queued when an exclusive operation is requested | Do they run first? When does "device busy" start for new commands? | Already-queued commands run first, in order. New commands are rejected from the moment the exclusive operation is accepted | S5 |
| P24 | Where the RTGM "device busy" period starts | Before writing the project copy, or only when the push begins | From the moment the apply request is accepted, so no SET lands between writing the copy and pushing it | S8 |
| P25 | Switching from current state to events without gaps | How a client avoids missing or double-applying events between reading state and receiving events | Subscribe first, then read a state that reports the sequence number it reflects, then apply only later events | S1 |
| P26 | What exactly a recording stores | The packet as the device adapter hands it over, or the raw transport bytes | The packet as the device adapter hands it over (transport framing and device envelope removed, otherwise unmodified) | S7 |
| P27 | QLC's automatic recovery | Turn it off so ARC decides when a device counts as disconnected, or keep it | Turn it off, or limit it to a short time | S3 |
| P28 | Hash reconnect details | What the hash covers; where it is stored; whether project changes committed since the last sync block a hash reconnect | Hash of the device's ACDB and workspace files, stored with the target record. A definitions import since the last sync blocks a hash reconnect | S4 |
| P29 | A download moves a connected device to a new project | When a download from a device already linked to project A opens project B, which takes over the device, what happens to the session's state that was built on project A? That is the RTC cache, the registrations and their decode descriptions, live subscriptions and running recordings | The download is an exclusive operation. Afterwards the session switches to project B: the RTC cache is cleared, registrations and subscriptions end with events, running recordings stop and stay labelled with project A, and clients subscribe again under project B | S4 |
| P30 | Push after an edit session has started | A device connects only without an edit session, but Tuning or Designer may start before the push. Is the push then rejected, or does it send committed data, or the current state? | Allow push only while the project has no edit session, the same condition as connecting, so a push always sends committed data. Pending Designer edits reach the device only through RTGM apply | S4 |

## 8. Open questions and risks

| # | Item | Owner | Blocks |
|---|---|---|---|
| OQ-1 / R1 | When will QLC offer packet streaming, device listing, and arrival and removal through its C API? | Developer, with the QLC team | Live monitoring and notifications over QDLC. Discovery over QDLC (listing devices, arrival and removal for FR-DC-10 and FR-DC-11) needs a stopgap until then: a small C++ addon over QLC's device discovery, or running `qlc --devices` |
| OQ-2 / R2 | Which devices report a file hash? Devices without one must download on every connection. Pushing instead is only ASSUMED to be acceptable (§4.1 Q8); confirm | Developer | Nothing |
| OQ-3 / R3 | Does re-initializing during an RTGM apply keep the running use case active? If not, ARC must restart it after the apply | Developer | S8 |
| OQ-4 / R4 | On which operating systems is QUTS available, and how is its Thrift interface definition distributed? | Developer | The QUTS adapter |
| OQ-5 | Audio logging: do gaps and format changes become inserted silence, or a new WAV file? | Developer | S7 |
| OQ-6 | Where are the existing RTM packet parsers the developer mentioned? None exist in this repository | Developer | S6 |
| R5 | The worker pool uses all CPU cores but one and could push live latency past 50 ms; the large-file-open measurement checks this | Implementer | Nothing |
| R6 | The Electron renderer's content security policy must allow `ws://127.0.0.1:*` for live-data sockets | UI team | S6 |
| R7 | The diag port is exclusive, so a QUTS service holding a device's port stops QDLC from using it; the UI must explain this choice | Developer | Nothing |
| R8 | Proprietary adapters with native code need builds for each OS and CPU | Adapter owners | Nothing |
| R9 | Desktop distribution ADR-4 expected device services in `services.json`; A2 chose children of the API instead | Developer, with the desktop-distribution owner | Nothing |

## 9. Proposed sections and delivery order (PROPOSED, not discussed)

| # | Section | Contents |
|---|---|---|
| S1 | Client event channel and project change events (C3, C5) | Event WebSocket and project change events. Independent of devices, so it can ship first |
| S2 | Device runtime foundation (A1, A2, B4, B-extra) | The new packages, supervisor, processes, extension loading, IPC, logging; `QueryHandler` returning `Promise` |
| S3 | Adapter SDK and first adapters (B1) | The common interface and event types; TCP/IP and simulator adapters first, then QUTS and QDLC |
| S4 | Targets and connection lifecycle (B2, Q7 to Q12) | Discovery API, connect, download, push, open device as project, target records, mode rules, simulator start |
| S5 | RTC (Q3, Q13, C1, C2) | GET and SET, queue, busy and disconnect results, cache, save to project |
| S6 | RTM live monitoring (B3, D1, D2, D4, D5) | Registrations, parsers and decoders in core, pipeline, live-data channel, MATLAB helper |
| S7 | Recording and audio logging (D3) | Raw recording, WAV, overrun, recordings API, conversions |
| S8 | RTGM (C4) | Designer edits while connected, validation, apply, read-back, three states |

The suggested order is S1, S2, S3 with TCP/IP and the simulator, S4, S5, S6, S7, S8. The QUTS and QDLC adapters follow once S5 works. The first device slice (S2 and S3) sets the runtime shape for everything after it, so it is a candidate for `arc-implement-strong`.

## 10. Cross-reference

| Discussion ID | Topic | HLD | Requirements |
|---|---|---|---|
| A1 | Packages and placement rule | ADR-01 | FR-DC-01 to FR-DC-06, NFR-DC-08, I1 |
| A2 | Processes, isolation, restart behaviour | ADR-02 | FR-DC-07, NFR-DC-03, I2, I8 |
| B1 | Adapter model, common interface, "not supported" | ADR-03 | FR-DC-01 to FR-DC-04, FR-DC-12 |
| B-extra | Threads, non-blocking adapters | ADR-17, part of ADR-03 | NFR-DC-01, NFR-DC-04 |
| B2, Q4, Q7 to Q12 | Targets, sync, modes, download as new project | ADR-04 | FR-DC-10, FR-DC-20 to FR-DC-31, I6 |
| B3 | Live data from device processes | ADR-09 | FR-DC-94, NFR-DC-07 |
| B4 | Node IPC | ADR-08 | None (an implementation choice) |
| Q3, Q13 | RTC device-only, explicit save, cache | ADR-05 | FR-DC-40 to FR-DC-44, FR-DC-49, I5 |
| C1 and its refinement | Queue, client limit, "device busy" | ADR-06 | FR-DC-45 to FR-DC-47, I3 |
| C2 | Disconnect semantics | ADR-07 | FR-DC-48, I4 |
| C3, C5 | Client event channel, project change events | ADR-10 | FR-DC-11, FR-DC-50 to FR-DC-53, I9 |
| C4 | RTGM apply | ADR-15 | FR-DC-80 to FR-DC-85 |
| D1 | Parsing and decoding | ADR-11 | FR-DC-63 |
| D2 | Live delivery | ADR-12 | FR-DC-64, FR-DC-65 |
| D3 | Recording and audio logging | ADR-13 | FR-DC-70 to FR-DC-76, I7 |
| D4 | Registrations | ADR-14 | FR-DC-60 to FR-DC-62 |
| D5 | Client protocol | ADR-16 | FR-DC-90 to FR-DC-93 |
| Q14 | Latency target | §7.2 M1 | NFR-DC-01 |

## 11. Glossary

| Term | Meaning |
|---|---|
| Target | A real device or a simulator that a project works with. The project keeps a record of each target |
| Session | The live connection to one target, run in its own device process |
| Synced | ARC knows which files the target is running: in this connection it downloaded them (creating the project), pushed them, or started the simulator from them. On reconnect, a device that reports a hash matching the last download or push also counts as synced; that path is agreed in principle only (P28). Synced does not mean the project and target are identical now; tuning values and pending Designer edits may differ afterwards |
| Exclusive operation | Download, push or RTGM apply. Nothing else runs on that target meanwhile; new commands get "device busy" |
| Registration | Monitoring of one module and log code on a target, shared by every user of it |
| Subscription | One client's use of a registration, with that client's settings (sample rate, channels, update rate) |
| Decode description | What core sends to a device process so it can decode a registration's payloads without database access |
| Device baseline | What the target is running: the files last pushed or downloaded, plus applied RTGM changes |
| Read-only (project) | The project has no active edit session |
| CKV, GKV | Calibration key vector and graph key vector. A CKV change switches which calibration applies; a GKV identifies a use case |
| QUTS | A Qualcomm service for device access, reached with a Thrift client |
| QDLC / QLC | Qualcomm Log Collector: a library that collects diag logs, one device per process |
| Node-API | Node's stable native-addon interface. Addons built with it keep working across Node versions |

## 12. Change log

| Date | Change |
|---|---|
| 2026-12-24 | First version: the discussion of 2026-12-23 and 2026-12-24 recorded for handover, after the developer asked for a clearer format than the template HLD |
| 2026-12-24 | Corrections after a review of this document by an agent with no prior context, each checked against the files: C3 routing relabelled AGREED IN PRINCIPLE; hash reconnect relabelled AGREED IN PRINCIPLE; "synced" defined precisely, including the simulator; the device-first exception to "outside a project"; no automatic restart of device processes; recording-tap order; WAV repair; the B3 token status; `SESSION_MODE` facts; P23 to P28 added; OQ-1 scope widened. The HLD and requirements document were aligned with the same labels |
| 2026-12-24 | Corrections after a second review by an agent with no prior context. The hash basis is restated, and pushing to a device without a hash is ASSUMED. Q7 no longer says "only". The C3 heading is split into agreed delivery rules and in-principle routing. For recordings, "unmodified" is agreed and which bytes are stored is open (P26). Shared sessions are marked AGREED (Q2, C1). The "unused" session modes are reworded. P29 (moving a device to a new project) is added. The developer is named as owner of every P item. The HLD's ADR-04, ADR-15, F6 and §5.9, and the requirements' FR-DC-50 and Synced definition, are aligned |
| 2026-12-24 | Corrections after a third review by an agent with no prior context. B2 states that an existing project can be synced by push or by download, with nothing pushed first. C4 states that the read-back is inside the exclusive operation. B2 labels the stored target record AGREED (Q9). §2.1 lists the requirements that come from the developer's brief. FR-DC-30 (use-case start and stop) is marked as an assumption. §0.2 says how heading labels and in-card labels combine |
| 2026-12-24 | Corrections after a fourth review by an agent with no prior context. C4 and D4: monitoring resumes only after the whole exclusive operation, read-back included; if re-initialization stops the use case, restarting it is PROPOSED to sit between re-initialization and read-back. The "first push sends committed data" claim is now conditional, and P30 is added (push after an edit session has started). The commit-only publishing rule (I9, C5, HLD §5.1 and §5.8) is limited to project change events. OQ-2 and R2 no longer present push as an agreed alternative for devices without a hash |

## Housekeeping notes for the next agent

- `.reference/qcom-log-collector` is an untracked clone for reading only. Don't commit it.
- On 2026-12-23, the root `package.json` was missing a comma after the `ai:model-tiers:smoke` script, which made the file invalid JSON. This was reported to the developer and has not been checked since.
- Quartz code search was available during the discussion; most facts in §3.1 were checked by reading the files directly.
