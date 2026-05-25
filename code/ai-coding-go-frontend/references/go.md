# Go Expert Reference

## Discovery

- Inspect `go.mod`, `go.work`, module path, Go version, build tags, generated code markers, and existing test helpers before editing.
- Locate entry points and boundaries: `cmd/`, `internal/`, `pkg/`, handlers, services, repositories, clients, middleware, migrations, config, background workers, and shutdown paths.
- Prefer existing dependency injection, logging, metrics, tracing, error conventions, and package layout over introducing a new stack.
- Check whether the repo uses `net/http`, Gin, Echo, Fiber, chi, gRPC, protobuf, sqlc, ent, GORM, pgx, OpenAPI, Cobra, Wire, Fx, or other established tools before changing patterns.

## Use Go's Strengths

- Favor small interfaces at consumption points. Do not create broad interfaces around concrete types unless tests, alternative implementations, or package boundaries need them.
- Use concrete types for construction and data ownership; use interfaces for behavior seams.
- Use structs and methods to make invariants visible. Avoid map-heavy or `interface{}` data plumbing when a typed model is available.
- Use generics for reusable data structures, typed helpers, or algorithmic duplication. Avoid generics when a simple function or interface is clearer.
- Use zero values intentionally: make default config safe, make optional behavior explicit, and document non-obvious zero-value semantics.
- Let the standard library carry weight: `context`, `errors`, `io`, `fs`, `net/http`, `encoding/json`, `slog`, `sync`, `time`, `testing`, `httptest`, and `cmp`/local diff helpers where available.
- Keep dependencies boring. Add a dependency only when it removes real complexity or matches the repo's established toolkit.

## Package and API Design

- Keep packages cohesive and acyclic. Prefer domain-oriented packages over generic `utils`, `common`, or `helpers`.
- Put unexported helpers near their only callers. Export only when another package needs a stable contract.
- Make exported names, errors, and types carry documentation-quality meaning.
- Keep transport types at the boundary. Convert HTTP/gRPC/database rows into domain/service types when the repo has a domain layer.
- Accept `context.Context` as the first parameter for I/O, RPC, database, queue, and long-running operations.
- Return errors instead of panicking except during startup configuration or impossible invariant failures.
- Wrap errors with useful context using `%w`; compare with `errors.Is` / `errors.As` when callers need programmatic handling.

## HTTP, gRPC, and API Work

- Preserve existing route shape, middleware order, auth behavior, status-code conventions, pagination, and error envelope format.
- Keep handlers thin: parse/validate, authorize, call service, map result to response.
- Decode JSON with size limits or existing helpers when available. Reject unknown fields only if the API already follows strict decoding.
- Set status codes deliberately: `400` for invalid input, `401/403` for auth, `404` for missing resources, `409` for conflicts, `422` only if the project uses it, `500` for unexpected server failures.
- For idempotent operations, preserve idempotency keys, retry safety, and transaction boundaries.
- For gRPC/protobuf, keep wire compatibility: never reuse field numbers, avoid renaming JSON names casually, and prefer additive changes.
- Add or update table tests for handlers and services. Include success, validation failure, not-found, auth/permission, conflict, and downstream error cases when relevant.

## Database and Transactions

- Keep transaction boundaries close to the use case that requires atomicity.
- Pass context through all DB calls.
- Avoid N+1 queries on list endpoints. Check existing preload/join/batching patterns.
- Choose query shapes deliberately: indexes, filtering, pagination, lock behavior, and row counts matter.
- Treat migrations as irreversible production events. Prefer backward-compatible migrations, avoid destructive changes without explicit instruction, and update queries/models together.
- For SQL, prefer placeholders and query builders already used by the repo. Never concatenate untrusted values.
- When adding nullable columns or fields, model nullability explicitly and align it with JSON/API behavior.

## Concurrency and Runtime

- Give every goroutine an owned lifetime: cancellation path, error propagation, and shutdown behavior.
- Use `errgroup`, worker pools, context cancellation, or the repo's equivalent for coordinated concurrency.
- Do not close channels from receiver side. Do not send on channels after cancellation without a select case.
- Protect shared mutable state with mutexes or channel ownership. Keep lock scope small and avoid callbacks while holding locks.
- Prefer channels for ownership transfer and coordination; prefer mutexes for protecting shared in-memory state.
- Use `sync.Once`, `sync.Pool`, atomics, and buffered channels only when their tradeoffs are understood and useful.
- For background workers, handle backpressure, retries, jitter, poison messages, graceful shutdown, and observability.
- For concurrency changes, run targeted tests with `-race` when feasible.

## Performance and Memory

- Measure before optimizing unless the performance issue is obvious from algorithmic complexity or I/O shape.
- Check allocations, query counts, response sizes, and hot loops before micro-optimizing syntax.
- Avoid unnecessary `[]byte` to `string` conversions, repeated JSON encoding, reflection-heavy paths, and large value copies in hot paths.
- Preallocate slices/maps when cardinality is known and meaningful.
- Stream large inputs/outputs with `io.Reader` / `io.Writer` patterns instead of loading everything into memory.
- Use deadlines and timeouts for network calls. Avoid unbounded retries.
- Add benchmarks only for stable, meaningful hot paths.

## Observability and Operations

- Keep logs structured and low-cardinality. Include request IDs, resource IDs, and operation names when available.
- Do not log secrets, credentials, tokens, PII, or full request bodies unless the repo has a safe redaction path.
- Emit metrics/traces at service boundaries, queue operations, external calls, and slow/error paths when the project has observability tooling.
- Preserve graceful startup and shutdown behavior: signal handling, HTTP server shutdown, worker draining, and DB/client cleanup.
- Surface configuration errors early during startup.

## Testing

- Prefer table-driven tests for logic with many cases.
- Use the repo's existing assertion/mocking libraries and fixture style.
- Keep tests deterministic: no real network calls, real clocks, random data without fixed seeds, or sleeps unless the repo has controlled helpers.
- Use `httptest`, fake clocks, fake clients, temp dirs, and transaction rollbacks where appropriate.
- Test exported behavior, not private implementation details, unless package-local tests are already the pattern.
- Include race/leak-sensitive tests when changing goroutine lifetimes.
- Useful commands:

```powershell
go test ./...
go test ./path/to/package -run TestName -count=1
go test ./path/to/package -race -count=1
go test ./path/to/package -bench . -benchmem
go test ./... -cover
go vet ./...
```

## Common Failure Checks

- Shadowed variables in error paths.
- Ignored errors from `Close`, `Rows.Err`, transaction rollback/commit, JSON encode/decode, response writes, or goroutines.
- Context lost between handler, service, DB, and client calls.
- Goroutine leaks, unbounded worker creation, unbounded queues, and missing shutdown cancellation.
- Data races in caches, maps, singletons, and tests using parallel subtests.
- SQL injection through dynamic ordering/filtering.
- Public API changes without frontend/client updates.
- Over-abstracted packages that hide the simple Go shape of the problem.

