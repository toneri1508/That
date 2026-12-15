# PROJECT BRIEF V3 – Web-based Intelligent SCADA & PLC Diagnostic System

Hard rules live in `.clinerules/`. This brief describes WHAT to build.
Each phase prompt in `docs/prompts/` describes WHEN and HOW MUCH to build.

---

## 1. Goal

Build a read-only, multi-machine Web SCADA that:
1. monitors Mitsubishi Q03UDVCPU machines over MC protocol,
2. logs runtime events and samples per machine,
3. learns each machine's normal timing and sequence,
4. when a machine stops abnormally, finds the blocking conditions from the PLC program
   and the live state, compares them with the baseline, and
5. uses Samsung Gauss to explain the evidence in Vietnamese and suggest inspection steps.

The diagnosis must be traceable: every claim points to a PLC value, a log event, a
program line or a baseline statistic.

## 2. Scope

### MVP (phases P00–P04)
One real machine, read-only monitoring, event log, history, web UI with live updates.
No AI. The MVP proves stable communication without disturbing the PLC.

### Full release (P05–P10)
Multiple machines, users and roles, PLC program analyzer, learning baseline,
Gauss integration, diagnosis, deployment.

### Non-goals (first release)
Writing to PLCs, control functions, HMI replacement, safety functions, local LLM,
GPU workloads, native GX Works2 project-file (.gxw) parsing, ladder graphics editor,
edge agents (keep an interface for them, do not build them).

## 3. Environment

| Item | Value |
|---|---|
| PLC | Mitsubishi Q03UDVCPU, GX Works2 Simple Project, Ladder + IL |
| Protocol | MC protocol 3E frame, binary, TCP, built-in Ethernet |
| Server | Windows 11, Core i5, 8 GB RAM, no GPU |
| Network | Isolated factory LAN; only the server reaches the Gauss endpoint |
| Clients | Browsers on the LAN |
| Stack | Python + FastAPI + WebSocket, SQLite (WAL), HTML5/CSS3/vanilla JS |
| Install | Offline: wheelhouse + local frontend assets |

The server's Python version must be confirmed (P00). All wheels are built for that version.

## 4. Architecture

```
Browsers (LAN) --HTTP/WS--> FastAPI app (1 process, asyncio)
                              |-- API layer (REST + WebSocket hub)
                              |-- Machine Registry (YAML profiles, validated)
                              |-- PLC Poller per machine --> MC 3E read-only client --> PLC
                              |-- Runtime Logger (event diff, samples, cycles, gaps)
                              |-- State Evaluator (machine state from profile expressions)
                              |-- Project Analyzer (IL/comment CSV -> rung expressions, graph)
                              |-- Learning Engine (statistics per machine, versioned baselines)
                              |-- Diagnosis Engine (deterministic evidence + context builder)
                              |-- Gauss Service (adapter, queue, rate limit, validator)
                              |-- SQLite (config DB + runtime DB, WAL, single writer)
```

Rules of separation:
- Acquisition (poller, logger) has priority. Analysis and Gauss calls run as background
  jobs with timeouts and never block acquisition.
- A single writer task owns database writes (queue + batch insert).
- The frontend talks only to the backend.
- An `EdgeAgent` ingestion interface (same event schema as the logger) is defined but not
  implemented.

## 5. Components

### 5.1 Machine profile (per machine, YAML, required)
See `docs/templates/machine_profile.example.yaml`. It contains PLC connection settings,
device ranges, tag groups with poll intervals, machine-state expressions, cycle signals,
alarm texts, the optional PLC-side first-out buffer map, and the project file version.
Machine state and cycles are defined here by the user. The software never guesses them.

### 5.2 PLC communication
Own minimal MC 3E read-only client (preferred over third-party libraries that expose
write functions). Features: address parser (hex/dec rules), block planner, batch/random
read, timeout, reconnect with backoff, per-machine request-rate limit, health metrics
(latency, error rate, last OK time), end-code logging, CPU state reading.

### 5.3 Runtime logger
- Events: value changes of tags. Fields: ts_utc_ms, machine_id, device, prev, curr,
  event_type, source, quality, time_resolution_ms, cycle_id.
- Samples: selected word values at their group interval.
- Cycles: start/end from profile signals, duration, step timings.
- Gaps: communication loss is stored as a gap record, never as zeros or STOP.
- Batch insert, indexes, retention, daily backup (SQLite backup API), integrity check.
- Record/replay: raw poll snapshots can be exported and replayed into the mock PLC.

### 5.4 Web UI (Vietnamese)
Pages: Overview, Machine Management, Machine Monitoring, Learning Center, AI Diagnosis,
PLC Project Explorer, History & Reports (CSV export). Live data via WebSocket diffs,
throttled, with reconnect and connection indicator.

### 5.5 PLC project analyzer
Inputs: IL program CSV and device comment CSV exported from GX Works2 (exact format
taken from sample files supplied by the user). Output: rungs as boolean expression trees,
coil/SET/RST/timer/counter targets, dependency graph, cross-reference, and live
evaluation: "Y10 is OFF because X1=ON (ANI X1) and TS0=OFF", with program name and step
number. Coverage report lists unsupported instructions, index-register addressing,
jumps (CJ/CALL), master control (MC/MCR), double coils and other uncertain parts.

### 5.6 Learning engine (statistics first)
Per machine and per learning session: cycle time, step durations, response times
(signal A -> signal B), transition order patterns, idle durations. Statistics: median,
p5/p95, p99, MAD, sample count. Users can mark exclusion periods (faults, maintenance,
changeover). Baselines are versioned and comparable. A baseline is valid only above a
minimum cycle count. ML (e.g. isolation forest) is optional later and must not replace
deterministic checks.

### 5.7 Gauss service
Adapter interface (`LLMClient`) so the diagnosis engine does not depend on the API shape.
Built only from the real company API documentation. Timeout, retry with backoff, request
queue, rate limit, token/usage logging, mock server for tests.
Gauss explains; it does not compute. Logic tracing, blocking conditions and statistics are
computed in Python and passed to Gauss as evidence.

### 5.8 Diagnosis engine
Trigger -> snapshot -> evidence -> context -> Gauss -> validate -> store -> display.
First-out priority: PLC-side first-out buffer > alarm bits order (with time resolution)
> event log > stuck sequence step vs baseline. Categories: blocking condition, symptom,
suspected cause, communication failure, unknown. A blocking condition is not a root cause.
If Gauss fails, a deterministic report is still shown.
Technicians can record the confirmed real cause; this becomes fault history.

## 6. Data

Two SQLite files: `config.db` (machines, projects, devices, comments, rungs, dependencies,
users, roles, audit_logs, baselines metadata) and `runtime.db` (events, samples, cycles,
gaps, anomalies, diagnosis sessions, evidence, gauss_usage). WAL mode, one writer,
indexes on (machine_id, ts). Repository layer isolates SQL so PostgreSQL migration is
possible later.
P00 must estimate data volume: machines × tags × change rate × days, and propose retention.

## 7. Security
Local users with hashed passwords (stdlib `hashlib.scrypt` preferred), roles:
viewer, technician, engineer, admin. Session cookie, CSRF-safe design, WebSocket auth,
audit log for configuration changes and diagnosis requests. Optional HTTPS with a local
certificate. Secrets outside the repo.

## 8. Testing
- Unit tests for parser, block planner, allowlist, expression evaluator, IL parser.
- Mock MC 3E TCP server in Python with scriptable device memory and fault injection
  (timeouts, error end codes, disconnects). GX Simulator2 is not assumed to accept
  external MC connections.
- Record/replay of real PLC data.
- Real PLC tests are read-only and scheduled with the user.
- Measure: poll stability, data loss, scan-time impact, CPU/RAM, diagnosis latency,
  Gauss response validity.

## 9. Phase plan

| Phase | Content | Exit criterion (summary) |
|---|---|---|
| P00 | Architecture design (documents only) | User approves ARCHITECTURE.md |
| P01 | Foundation, config, DB, offline packaging | Offline install works on a clean PC |
| P02 | MC 3E read-only client, poller, mock PLC | 8 h stable on 1 real PLC, scan-time delta reported |
| P03 | Runtime logger, state evaluator, record/replay | Event log matches PLC on test scenarios |
| P04 | Monitoring UI + WebSocket + history (MVP end) | 3 browsers live, no data loss |
| P05 | Multi-machine management, users, roles, audit | 2+ machines isolated, roles enforced |
| P06 | PLC project analyzer + Explorer | Coverage report on real program, live "why OFF" works |
| P07 | Learning engine (statistics) | Baseline from real data, anomalies on replayed faults |
| P08 | Gauss service | Valid structured answers from real API, Vietnamese checked |
| P09 | Diagnosis engine + UI | Evidence-backed diagnosis on replayed and real stops |
| P10 | Deployment and operations | Windows service, backups, Vietnamese runbook |

## 10. Information required from the user
1. Number of machines for the first rollout; IP of each PLC; free built-in Ethernet connections.
2. MC protocol Open Setting added on each PLC (port number).
3. A filled machine profile for the first machine (state expressions, cycle signals, tag groups).
4. Sample IL CSV and comment CSV exported from GX Works2 (can be sanitized).
5. Whether a PLC-side first-out buffer may be added by the PLC engineer.
6. Server Python version; a PC with internet for building the wheelhouse.
7. Gauss API documentation or a sanitized request/response example; confirmation that
   the server can reach the endpoint; company policy on sending PLC program text to Gauss.
8. Users and roles; data retention requirement.
