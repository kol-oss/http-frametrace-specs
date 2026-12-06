# Product Vision

## Product

`http-frametrace` is a web platform for learning HTTP/2 and HTTP/3 protocol internals through controlled, inspectable simulations.

## Problem

HTTP/2 and HTTP/3 behavior (multiplexing, streams, flow control, HPACK/QPACK, QUIC transport effects, error handling) is difficult to understand from specifications alone. Existing tools either show low-level packet captures, require local setup, or focus on performance benchmarking rather than educational explanation.

## Vision

Provide a controlled browser-based environment where a user can configure a protocol scenario, run it against an isolated simulation runtime, and inspect a normalized timeline that explains what happened, why it happened, and which RFC defines the behavior.

## Target Value

- Make protocol internals observable at the right abstraction level (events/states, not raw packet dumps).
- Make runs reproducible enough for learning by using controlled scenario inputs and deterministic workload profiles.
- Make results safe to view by sanitizing captured data before returning it to the client.
- Make the platform usable on a local machine (Windows + Docker Desktop or Linux).

## Success Criteria

- A signed-in user can configure, submit, observe status, and inspect a completed simulation without external tools.
- A completed run shows a timeline with per-client state, server state, and overall system state at selected time points.
- Every timeline event type shown to users has a curated educational explanation and at least one RFC reference.
- The system enforces one active run per user and a global concurrent-run limit.
- Every run environment is cleaned up after completion, failure, timeout, or cancellation.
- No unsanitized secrets, tokens, private keys, or raw sensitive headers are exposed in results/exports.

## Non-Goals

- Performance benchmarking or load-testing product.
- Side-by-side protocol comparison UI.
- Raw PCAP-first analysis workflow.
- Arbitrary user-supplied code or traffic targets.
