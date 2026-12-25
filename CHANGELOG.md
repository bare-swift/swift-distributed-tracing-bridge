# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.4.0] - 2026-12-25

### Changed

- Depends on swift-otlp-exporter 1.0 (was 0.x), so the package can share a build with the rest of the ecosystem (RFC-0054). In SwiftPM, `from: "0.1.0"` stops below 1.0.0. The 1.0 APIs match the last 0.x, so nothing else changes. Also moves to swift-tracing-otlp 0.5, which is on the same 1.0 dependency.

## [0.3.0] - 2026-12-20

### Changed
- Depends on swift-bytes 1.0 (was 0.x), so the package can share a build with the rest of the ecosystem (RFC-0054). In SwiftPM, `from: "0.1.0"` stops below 1.0.0. The 1.0 APIs match the last 0.x, so nothing else changes. Also raises the floors to swift-otlp-exporter 0.2 and swift-tracing-otlp 0.4, which are on the same 1.0 dependencies.
- Minimum toolchain raised to Swift 6.4 (`swift-tools-version: 6.4`), per [RFC-0044](https://github.com/bare-swift/bare-swift/blob/main/rfcs/0044-swift-6.4-toolchain-floor.md). CI now builds and tests on Swift 6.4 on macOS and Linux. No source or API changes.

## [0.2.0] - 2026-05-14

### Added
- W3C TraceContext extract/inject in `OTLPTracer.extract(_:into:using:)` and `OTLPTracer.inject(_:into:using:)`. v0.1's no-op stubs are replaced with real implementations using swift-tracing-otlp v0.3's `OTLP.TraceContext.parse(traceparent:)` + `.traceparent` accessor.
- 11 new tests covering W3C propagation: canonical extract, missing header, malformed length, uppercase hex (rejected), all-zero traceID (rejected), non-`00` version (rejected), inject with no context, valid inject shape, inject+extract round-trip, extract→startSpan chain, full-header round-trip.

### Changed
- swift-tracing-otlp dep bumped 0.1.0 → 0.3.0 (brings `OTLP.TraceContext` value type added in Phase 14B).

### Migration (v0.1 → v0.2)
- **Non-breaking.** v0.1 callers using `extract` / `inject` got no-ops; v0.2 callers get W3C behavior. Same method signatures.
- Adopters who previously plumbed `traceparent` manually in their HTTP middleware can now rely on `InstrumentationSystem.instrument.extract` / `.inject`.

### Cascading benefit
- swift-log-bridge v0.1 + swift-metrics-bridge v0.1 auto-pick-up cross-process trace IDs via `ServiceContext.otlpTraceIDs` (which v0.2 now populates from inbound HTTP `traceparent` headers). No code changes required in those packages.

### Phase 18
- Tranche 18A of [RFC-0023](https://github.com/bare-swift/bare-swift/blob/main/rfcs/0023-phase-18-anchor-swift-distributed-tracing-bridge-w3c.md). Closes the in-process-only limitation of the Apple-frontend → bare-swift-OTLP adapter trinity.

## [0.1.0] - 2026-05-09

### Added
- `OTLPTracer` — Sendable `Tracer` (and `LegacyTracer`/`Instrument`) implementation that buffers ended spans and emits `Bytes` ready for `HTTP POST /v1/traces` via `flushExport()`.
- `OTLPSpan` — Sendable `Span` implementation with reference semantics (final class + `Mutex<State>`).
- `OTLPTraceIDs` and `OTLPTraceIDsKey` — bare-swift custom `ServiceContext` key for trace correlation in v0.1 (W3C TraceContext / B3 / Jaeger deferred to v0.2).
- All 9 `Tracing.Span` protocol methods: setStatus, addEvent, addLink, recordError (semantic-convention `exception.type/.message/.escaped`), attributes mutation, operationName mutation, end.
- All 11 `SpanAttribute` variants mapped to `OTLP.AnyValue` (incl. forward-compat sentinel).
- `flushExport()` returns OTLP-encoded `Bytes` ready for HTTP POST.
- `takeBufferedSpans()` returns `[OTLP.Span]` for testing or custom transport.
- `DistributedTracingBridgeError` typed-error enum (no cases in v0.1; reserved for v0.2 propagation errors).
- DocC documentation, full README example, NOTICE crediting Apple's swift-distributed-tracing.

### Dependencies
- `swift-tracing-otlp` 0.1.0.
- `swift-otlp-exporter` 0.1.0 (transitive but pinned).
- `swift-bytes` 0.1.0 (transitive).
- `apple/swift-distributed-tracing` 1.0.0+ — **second non-bare-swift dep in the ecosystem**. Has minimal transitive deps (only swift-service-context); preserves RFC-0001.

### Limitations (out of scope for v0.1)
- W3C TraceContext / B3 / Jaeger extract/inject. `Tracer.extract`/`inject` are no-ops in v0.1; use `context.otlpTraceIDs` directly.
- Sampling (head or tail). All spans are recorded.
- Periodic / background flusher. Caller-driven only.
- `activeSpan(identifiedBy:)` returns `nil` in v0.1.
- Cross-tracer span links.
- HTTP transport — caller wires URLSession / async-http-client / NIO.
