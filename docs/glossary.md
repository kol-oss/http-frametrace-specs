# Glossary

Domain terms with product-specific meanings for the `http-frametrace` platform.

## Terms

| Term | Definition | Related Spec IDs |
|------|------------|------------------|
| **HTTP/2** | Application-layer protocol (RFC 9113, formerly RFC 7540) using binary framing, multiplexed streams, HPACK header compression, and flow control over a single TCP connection. | `SIM-PROTO-01`, `CAP-H2-01` |
| **HTTP/3** | Application-layer protocol (RFC 9114) running over QUIC, providing multiplexed streams without TCP head-of-line blocking. | `SIM-PROTO-01`, `CAP-H3-01` |
| **QUIC** | Transport protocol (RFC 9000) over UDP providing encrypted, reliable, multiplexed transport with integrated TLS 1.3. | `CAP-H3-01`, `ANN-EVT-01` |
| **Simulation Run** | One execution of a validated scenario: environment created, traffic generated, events captured, normalized, and environment destroyed. | `JOB-RUN-01`, `DOC-LIFE-01` |
| **Scenario Configuration** | User-defined set of parameters for a simulation run (protocol, client mix, network conditions, duration). | `SIM-CFG-01`, `CFG-FORM-01` |
| **Client Slot** | One of 96 fixed grid positions in a scenario. Each slot has an assigned client type. | `SIM-CLIENT-01`, `CFG-FORM-01` |
| **Client Type** | Predetermined workload profile assigned to a client slot: Light API Poller, Media Streamer, Parallel Burst, Heavy Payload, or Not Active. | `SIM-CLIENT-01` |
| **Active Client** | A client slot whose type is not Not Active. Minimum 1, maximum 96 per scenario. | `SIM-CLIENT-01` |
| **Start Mode** | How active clients begin traffic: Burst (all at once) or Ramp-Up (staggered over an initial window). | `SIM-CFG-01` |
| **Network Profile** | The set of network impairment parameters applied to the simulation network (latency, jitter, loss, bandwidth limit). | `SIM-NET-01`, `DOC-NETEM-01` |
| **tc netem** | Linux traffic control network emulator used to apply latency, jitter, packet loss, and bandwidth limits to simulation traffic. | `DOC-NETEM-01` |
| **Timeline** | Interactive visualization of normalized simulation events over time, with playback/scrubbing and state inspection. | `TIM-VIEW-01` |
| **Timeline Event** | A normalized, timestamped record of a protocol or system occurrence derived from captured traces. | `CAP-NORM-01`, `TIM-VIEW-01` |
| **Overall System State** | Derived view of system-wide behavior at a selected time point (e.g., flow-control blockage, HOL blocking impact, independent QUIC stream progress). | `TIM-STATE-01` |
| **Educational Annotation** | Curated explanation attached to an event type/state: what happened, why it happened (protocol mechanism), and RFC reference(s). | `ANN-EVT-01` |
| **RFC Reference** | Link to an authoritative protocol specification section (RFC 9113/7540 HTTP/2, RFC 9114 HTTP/3, RFC 9000 QUIC, RFC 7541 HPACK, RFC 9204 QPACK). | `ANN-EVT-01` |
| **qlog** | Structured QUIC/HTTP/3 event log format used as the primary HTTP/3 capture source. | `CAP-H3-01` |
| **Frame Trace** | Structured HTTP/2 frame/event capture used as the primary HTTP/2 capture source. | `CAP-H2-01` |
| **Normalization** | Conversion of protocol-specific captures (qlog/frame trace) into the canonical timeline event model used by UI and metrics. | `CAP-NORM-01` |
| **Sanitization** | Removal of secrets, tokens, private keys/certificates, sensitive headers, and unnecessary internal identifiers from captured/derived data before storage or return. | `CAP-SAN-01` |
| **Run Queue** | FIFO queue of submitted runs waiting for a global execution slot. | `JOB-QUEUE-01` |
| **Active Run** | A run in `queued`, `running`, or `processing` state for a user; a user may have at most one active run. | `JOB-RUN-01` |
| **Global Concurrency Limit** | Maximum number of runs executing simultaneously across all users. Default 2 (configurable). | `JOB-QUEUE-01` |
| **Saved Scenario** | A scenario configuration persisted in the database for the signed-in user. | `CFG-SAVE-01` |
| **Export Bundle** | A JSON file exported by the user. Contains scenario config only when no result exists, or scenario config + timeline + metrics + metadata when a result exists. | `CFG-EXPORT-01` |
| **Flow Control** | Mechanism limiting how much data can be sent before window updates (HTTP/2/HTTP/3 stream and connection windows). | `ANN-EVT-01`, `TIM-STATE-01` |
| **Head-of-Line (HOL) Blocking** | In HTTP/2 over TCP, a lost TCP packet delays delivery of subsequent data, affecting streams sharing the connection. QUIC/HTTP/3 avoids TCP-level HOL blocking by per-stream delivery. | `ANN-EVT-01`, `TIM-STATE-01` |

## Normative Language (RFC 2119)

Used in functional requirements (`docs/functional-requirements/`):

| Keyword | Meaning |
|---------|---------|
| **MUST** | Absolute requirement; violation is non-conformance. |
| **MUST NOT** | Absolute prohibition. |
| **SHOULD** | Recommended; deviation requires a documented reason. |
| **SHOULD NOT** | Discouraged; use requires a documented reason. |
| **MAY** | Optional; no preference implied. |

## Abbreviations

| Abbreviation | Expansion |
|--------------|-----------|
| ADR | Architecture Decision Record |
| API | Application Programming Interface |
| FA | Functional Area |
| FIFO | First In, First Out |
| FR | Functional Requirement |
| HOL | Head-of-Line |
| HTTP | Hypertext Transfer Protocol |
| JSON | JavaScript Object Notation |
| NFR | Non-Functional Requirement |
| OIDC | OpenID Connect |
| QUIC | QUIC transport protocol (RFC 9000 name) |
| RFC | Request for Comments |
| SPA | Single Page Application |
| TCP | Transmission Control Protocol |
| TLS | Transport Layer Security |
| TTL | Time To Live |
| UDP | User Datagram Protocol |
| UI | User Interface |
