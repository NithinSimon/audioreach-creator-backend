<!--
 Copyright (c) Qualcomm Technologies, Inc. and/or its subsidiaries.
 SPDX-License-Identifier: BSD-3-Clause
-->

# Device Connectivity: Requirements

**Date:** 2026-12-24
**Status:** Draft. Consolidated from the developer's brief and the developer's answers in the design discussion of 2026-12-23 and 2026-12-24. The written form has not been reviewed yet. The extended record (linked below) gives the status of every detail. If a requirement here reads more firmly than the record, the record's label applies.
**Design:** [Device Connectivity HLD](../design/device-connectivity-hld.md) (standard template) and [Extended HLD and discussion record](../design/device-connectivity-hld-extended.md) (the full discussion, for handover)

## 1. Context

### 1.1 Problem statement

ARC's backend works offline only. It opens ACDB and workspace files into a project, edits them and writes files back. ARC must also discover devices (mobile devices, Windows PCs, IoT devices, simulators and future families) and connect to them through different mechanisms (QUTS, QDLC, TCP/IP and future ones). Connected devices are then used for:

- real-time calibration (RTC);
- real-time monitoring (RTM), recording and audio logging;
- real-time graph modification (RTGM).

Several clients (ARC UI, MATLAB, browser apps, AI tools) work with the same devices at the same time. Performance and maintainability are the main decision criteria.

### 1.2 What this builds on

- Projects, edit sessions, session modes and pending changes (`edit_actions`, staging, commit).
- The open-file flow (`UploadFileCommand`) and file generation from a project (`DownloadFileQuery`).
- Calibration encoding and decoding in `@arc/core`. Module and parameter definitions carry `rtmLogCode` and `toolPolicies` (RTC, RTC_READONLY, RTM), and the workspace `rtc_config` holds per-processor RTC sizes.
- The desktop runtime: `@arc/runtime-host`, a per-user API that listens on loopback only, and bundled Node 22.
- Client identity (`X-ARC-Client-Instance-Id`) and the structured logging convention.

### 1.3 Constraints already settled

- Adapters are Node.js (ESM) packages. Native SDKs are wrapped as Node-API addons. Code in another language runs behind a thin Node adapter.
- QUTS is a separate service. ARC reaches it with a TypeScript Thrift client and keeps one QUTS connection per device. All ARC clients reach a device through the backend. QUTS has its own device-discovery method.
- QDLC is the open-source QLC library (`github.com/qualcomm/qcom-log-collector`). Each instance serves one device, its calls block, and ARC manages its lifecycle. Its C API lists no devices and streams no packets yet.
- One to three targets are connected at a time; one of them may be a simulator.

## 2. Definitions

| Term | Definition |
|---|---|
| Device adapter | Extension that implements a device family: its commands, services and ARC capabilities |
| Communication adapter | Extension that implements a mechanism (QUTS, QDLC, TCP/IP) |
| Target | A real device or a simulator that a project works with. A project keeps a record of each of its targets |
| Session | The live connection to one target |
| Synced | ARC knows which files the target is running, because in the current connection ARC downloaded them (creating the project), pushed them, or started the simulator from them. A device that reports a file hash equal to the one recorded at the last download or push also counts as synced. That rule is agreed in principle only; its details are decided in the S4 LLD. It does not mean the project and the target are identical now: calibration values and pending Designer edits may differ afterwards (FR-DC-27) |
| Exclusive operation | Download, push or RTGM apply. Nothing else runs on that target while it is in progress |
| Registration | Monitoring of one module and log code on a target, shared by all its users |
| Subscription | One client's use of a registration, with that client's settings |
| Recording | Monitoring data written to disk on the backend |
| Audio logging | A recording that also produces WAV files |
| Device baseline | What the target is running: the files last pushed or downloaded, plus applied RTGM changes |
| Client instance | One launch of a client, identified by `X-ARC-Client-Instance-Id` |

## 3. Functional requirements

### 3.1 Adapters and extensions

| ID | Requirement |
|---|---|
| FR-DC-01 | ARC supports two independent extension types: device adapters and communication adapters. |
| FR-DC-02 | A device adapter declares which communication adapters it supports. ARC offers a device and mechanism pair when both adapters are installed and load. |
| FR-DC-03 | Device adapters use one common connection interface, whatever the mechanism underneath. |
| FR-DC-04 | An operation that a device or mechanism cannot perform returns "not supported". The capabilities reported at connect show what is available. |
| FR-DC-05 | ARC finds and loads installed adapters at runtime. Installing a compatible adapter does not require rebuilding ARC. |
| FR-DC-06 | Open-source and proprietary adapters can be installed independently of each other and of ARC. |
| FR-DC-07 | An adapter that fails to load, or keeps failing, does not stop ARC from starting. It is disabled and reported. |
| FR-DC-08 | Several device families and mechanisms can be in use at the same time. |

### 3.2 Discovery

| ID | Requirement |
|---|---|
| FR-DC-10 | ARC lists the devices it can reach through all available pairs, without a project. Discovery is the only device operation that works outside a project. The one exception is the device-first operation in FR-DC-24, which creates its project as it runs. |
| FR-DC-11 | When a device arrives or is removed, the list is updated and clients are notified. |
| FR-DC-12 | Results that belong to the same physical device are grouped where the adapters can tell, for example by serial number. The user chooses the device and then the mechanism. |

### 3.3 Projects, targets and connections

| ID | Requirement |
|---|---|
| FR-DC-20 | A project has at most one real-device target and at most one simulator target at a time. A device is a target of at most one project at a time. |
| FR-DC-21 | A device can connect to a project only while the project has no edit session (read-only). |
| FR-DC-22 | While a device is connected, Tuning and Designer sessions can be started; DiffMerge and DiscoveryWizard sessions cannot. |
| FR-DC-23 | Connecting checks that the device offers the services ARC needs, and reports the ARC capabilities available over that connection. |
| FR-DC-24 | For a device that has no project, one operation does four things: connect, download the device's ACDB and workspace files, open them as a new project with the existing open-file flow, and make the device that project's target. |
| FR-DC-25 | A download from a connected device always opens a new project, and the device becomes that project's target. The earlier project keeps its data. |
| FR-DC-26 | A push writes the project's files and sends them to the connected device. |
| FR-DC-27 | RTC, RTM and RTGM require a synced target (see Definitions). A device target is synced after a download or push in the current connection; a simulator is synced when ARC starts it from the project. Using a file hash to reconnect without downloading or pushing again is agreed in principle. The developer raised the hash and said old devices without one must download. What the hash covers and where it is stored are decided in the S4 LLD. |
| FR-DC-28 | A project keeps a record of each of its targets, and the target's live state is shown with the project. After a backend restart, every target shows as disconnected. What the record contains is decided in the S4 LLD; the working assumption is device identity, last sync time, and file hash when available. |
| FR-DC-29 | A simulator starts from the project's current state, including uncommitted changes, and can run in any edit mode. In DiffMerge it is used only to confirm the merge result: running use cases, reading values and monitoring. SET, push and apply are not allowed there. |
| FR-DC-30 | ARC can start and stop use cases on a target whose adapter supports it. This is a working assumption drawn from the DiffMerge scenario, where the simulator "can run some use cases". It has not been confirmed; see the extended record. |
| FR-DC-31 | Disconnecting, whether requested or caused by a failure, releases the device and its resources, and clients are notified. |

### 3.4 Real-time calibration

| ID | Requirement |
|---|---|
| FR-DC-40 | Clients can read calibration from a synced target, for active and passive use cases. |
| FR-DC-41 | Writing calibration (SET) changes only the target; the project database does not change. |
| FR-DC-42 | Saving device values to the project is an explicit user action that uses the existing Tuning-mode commands. |
| FR-DC-43 | Device-specific calibration operations are available through the device adapter. |
| FR-DC-44 | Each change names its target. ARC does not restrict changes to one target at a time. |
| FR-DC-45 | Device commands for a target run one at a time, in arrival order, across all clients. A client's own commands keep their order when the client waits for each response before sending the next. |
| FR-DC-46 | Each client has a limit on queued commands per target. Requests beyond the limit are rejected. |
| FR-DC-47 | While a download, push or RTGM apply runs on a target, new commands for that target are rejected as "device busy". |
| FR-DC-48 | When a target disconnects, queued commands fail as "not executed" and the command in progress fails as "outcome unknown". None of them runs after reconnecting. |
| FR-DC-49 | Each session has a cache with the project data RTC needs and the last-known device values. It is cleared whenever something can change the calibration data or which data applies. That includes at least CKV changes, GKV or use-case changes, SETs, RTGM apply, project edits that affect it, and disconnection. |

### 3.5 Device notifications and client events

| ID | Requirement |
|---|---|
| FR-DC-50 | ARC receives device notifications, including at least disconnection, CKV changes and use-case changes. It keeps its own state (cache, registrations, target state) consistent with them and notifies interested clients. Updating its own state before notifying clients is agreed in principle; confirm it in the S1 LLD. |
| FR-DC-51 | After a command commits, the project's other clients receive an event listing the entities the command changed. Opening a file, committing, discarding, and starting or ending a session also produce events. |
| FR-DC-52 | An event caused by a client request identifies that client instance. Events that come from a device have no originating client. |
| FR-DC-53 | Events are delivered live and are not replayed. Events carry sequence numbers per event stream, so a client can detect a gap and re-read the current state. How streams are grouped, for example per device or per project, is decided in the S1 LLD. |

### 3.6 Real-time monitoring

| ID | Requirement |
|---|---|
| FR-DC-60 | A client can register monitoring for a module of an active use case on a synced target, using the module's known log code. |
| FR-DC-61 | A registration is shared by all clients and recordings that use it. Monitoring on the device is turned on for the first user and off after the last. |
| FR-DC-62 | A registration pauses when its use case stops or the target re-initializes for an RTGM apply, and resumes when the module is active again. It ends if the module no longer exists or the target disconnects. A client's subscriptions end when the client's event connection closes. |
| FR-DC-63 | ARC parses monitoring packets, including packets that carry PCM in one parameter and other data in others. It decodes parameter values with the project's definitions. |
| FR-DC-64 | Live data can be adapted per client: sample rate, channels and update rate. |
| FR-DC-65 | A slow live client may lose data and is told when it does. It never delays other clients or recording. |

### 3.7 Recording and audio logging

| ID | Requirement |
|---|---|
| FR-DC-70 | ARC records monitoring data on the backend, independently of clients, and never drops data silently. |
| FR-DC-71 | By default, a recording keeps the monitoring packets unmodified, with an index that allows decoding them later. Making this optional for long audio-logging sessions has not been discussed. |
| FR-DC-72 | A recording continues when the client that started it disconnects. It stops when asked to, at a configured duration or size limit, or when the target disconnects. |
| FR-DC-73 | If the disk cannot keep up or is full, the recording stops with an error. The file is kept and marked incomplete. |
| FR-DC-74 | Audio logging produces WAV files for the selected PCM streams, ready as soon as logging stops. |
| FR-DC-75 | Recordings can be converted to other formats, for example CSV or MATLAB, on request. |
| FR-DC-76 | Recordings and live data from a simulator and from a device can be compared; each is labelled with its target. |

### 3.8 Real-time graph modification

| ID | Requirement |
|---|---|
| FR-DC-80 | While a use case runs on a synced device, the user can work in Designer mode: add and remove modules, change the connections those changes need, and set calibration for new modules. The changes are stored in the project and are not sent to the device. |
| FR-DC-81 | Before applying, ARC rejects changes that add subgraphs, break graph connectivity, would make the use case non-executable, or that the device does not support. |
| FR-DC-82 | Applying usually sends a copy of the project's latest data to the device, including uncommitted Designer edits, and re-initializes the device. Nothing else runs on that device in the meantime. The working assumption, not discussed, is that a device adapter may apply the changes another way if its device supports it. |
| FR-DC-83 | After a successful apply, ARC reads back the actual calibration of the affected use case and makes it available as device values. The project's values do not change. |
| FR-DC-84 | ARC keeps three states distinct: the project's graph, the changes pending for the device, and the device's actual state. |
| FR-DC-85 | After an apply, new modules can be used for RTC and RTM, and monitoring of removed modules ends. |

### 3.9 Clients

| ID | Requirement |
|---|---|
| FR-DC-90 | Several clients (ARC UI, MATLAB, browser apps, AI tools) can use the same target at once through the backend. No client needs its own device connection. |
| FR-DC-91 | Clients send requests over REST and receive events and live data over plain WebSocket. |
| FR-DC-92 | Long operations (download, push, RTGM apply, opening a device as a project) report progress and completion. |
| FR-DC-93 | ARC provides a MATLAB client helper. |
| FR-DC-94 | Clients connect for live data at the address the backend gives them. They never build device addresses themselves. |

## 4. Invariants

- **I1:** Only the API process accesses the project database.
- **I2:** Adapter code never runs in the API process.
- **I3:** A target runs at most one ARC device command at a time.
- **I4:** A command that was still queued when its target disconnected never runs.
- **I5:** Device values never replace project values without an explicit user action.
- **I6:** RTC, RTM and RTGM run only on synced targets.
- **I7:** Recording never drops data silently.
- **I8:** A failure in one target's processing does not end another target's session or the API.
- **I9:** Project change events are published only for committed changes. Device events and operation progress are published as they happen.

## 5. Non-functional requirements

- **NFR-DC-01 Latency:** ARC adds at most 50 ms (p95) between receiving an RTM packet and sending it to clients, at the representative load with three targets.
- **NFR-DC-02 Representative load:** per target, 30 kHz PCM on three channels in packets every 20 ms, plus about 50 other parameter payloads. One to three targets, one possibly a simulator, and one to three clients. These figures are representative, not maximums.
- **NFR-DC-03 Isolation:** a failure in one target's code is contained away from other targets and from the API (I8).
- **NFR-DC-04 Responsiveness:** RTM load on one target must not slow RTC on another target, or ordinary API requests.
- **NFR-DC-05 Platforms:** ARC runs on Windows, Linux and macOS. Each adapter states the platforms it supports; QDLC supports Windows and Linux only.
- **NFR-DC-06 Distribution:** device connectivity works with the desktop runtime artifact. Native adapter code uses Node-API and is built for each OS and CPU.
- **NFR-DC-07 Remote readiness:** nothing in the design blocks remote clients later, once authentication, TLS and listening beyond loopback are added.
- **NFR-DC-08 Maintainability:** `@arc/core` stays framework-free, and adapter authors depend only on the published adapter SDK.

## 6. Out of scope

- Remote and multi-user deployment, authentication and TLS. The desktop-distribution design defers these.
- Device processes on a machine other than the one running the API.
- Device sessions that survive an API restart.
- Automatically matching an existing project with a device.
- Replaying events a client missed.
- Enforcing that changes go to only one target at a time.
- Live monitoring and live device notifications over QDLC, until QLC streams packets.
- Designing for more than a handful of targets.

## 7. Open questions

- **OQ-1:** When will QLC offer packet streaming, device listing, and arrival and removal notifications through its C API? This decides when RTM and live notifications work over QDLC.
- **OQ-2:** Which devices report a file hash? This decides where reconnecting without a download or push is possible.
- **OQ-3:** Does re-initializing a device during an RTGM apply keep the running use case active, or must ARC restart it?
- **OQ-4:** On which operating systems is QUTS available, and how is its Thrift interface definition distributed? This affects how the QUTS adapter is packaged.
- **OQ-5:** In audio logging, how do gaps and format changes appear in WAV files: as inserted silence, or as a new file?
- **OQ-6:** The developer mentioned existing RTM packet parsers that should live in core. Where are they? This repository has none today.
