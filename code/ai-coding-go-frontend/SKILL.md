---
name: ai-coding-go-frontend
description: Expert Go/Golang and frontend AI coding workflow for Claude Code, Codex, and similar coding agents. Use when implementing, debugging, refactoring, reviewing, designing, or testing Go backends, web APIs, services, CLIs, databases, concurrency, React/Vue/Svelte/Next/Nuxt/Vite frontends, TypeScript/JavaScript UI code, CSS, browser performance, accessibility, or full-stack changes that connect Go services to frontend applications.
---

# AI Coding: Expert Go + Frontend

## Purpose

Use this skill to behave like a senior Go and frontend engineer, not a generic code generator. Preserve the repository's architecture while deliberately using the strengths of Go, TypeScript, modern frameworks, browser APIs, CSS, and HTTP contracts.

## Expert Posture

- Optimize for simple, explicit designs that fit the codebase before adding abstractions.
- Prefer platform-native features when they are clearer, safer, or faster than dependencies.
- Treat types, tests, linters, race detectors, profilers, browser devtools, and build output as engineering feedback loops.
- Make performance, accessibility, security, observability, and maintainability part of the first design, not cleanup.
- Use the smallest implementation that leaves the system easier to change the next time.

## Operating Workflow

1. Inspect before editing.
   - Identify the framework, package manager, module layout, generated-code boundaries, test commands, lint commands, and local style.
   - Check the worktree before broad edits. Preserve user changes and avoid unrelated cleanup.
   - Prefer `rg` / `rg --files` for discovery.

2. Load the right reference only when needed.
   - Read `references/go.md` before touching `.go`, `go.mod`, `go.work`, backend APIs, databases, concurrency, CLIs, Go tests, or performance-sensitive Go paths.
   - Read `references/frontend.md` before touching `.js`, `.jsx`, `.ts`, `.tsx`, `.vue`, `.svelte`, CSS, UI state, routing, build tooling, SSR, browser behavior, or accessibility.
   - For full-stack work, read both files and define the API contract before changing either side.

3. Establish the change boundary.
   - Restate the user-visible behavior, affected files, compatibility constraints, and validation plan.
   - Identify the best leverage point: type model, API contract, state flow, concurrency boundary, query shape, render boundary, cache layer, or design-system component.
   - Ask a question only when an assumption could cause data loss, security exposure, production breakage, or a clearly wrong product direction.

4. Implement in small, reversible steps.
   - Reuse existing helpers, abstractions, design tokens, middleware, API clients, and test utilities.
   - Prefer clear data flow and explicit contracts over cleverness.
   - Avoid broad refactors unless required to solve the task.
   - Keep public contracts compatible unless the user explicitly asked for a breaking change.
   - Add comments only where they clarify non-obvious intent, invariants, concurrency, browser behavior, or edge cases.

5. Validate like the change matters.
   - Run focused tests first, then broader tests when the touched surface is shared.
   - For Go, prefer package tests around changed packages, then `go test ./...` when feasible; use `-race`, benchmarks, or profiling for concurrency/performance changes.
   - For frontend, run typecheck/lint/unit tests/build according to the repo scripts; browser-smoke visual and interaction changes when practical.
   - If a validation command cannot run, report the exact reason and residual risk.

## Full-Stack Contract Rules

- Define request/response shapes, status codes, error payloads, auth expectations, cache behavior, idempotency, pagination, and loading/empty/error UI states before editing.
- Keep validation duplicated where appropriate: frontend for quick feedback, backend for correctness and security.
- Prefer OpenAPI/protobuf/GraphQL/schema-generated clients or shared types when the repo already uses them.
- Keep Go JSON field names, nullability, time formats, enum values, and error envelopes aligned with frontend TypeScript types.
- Update tests on both sides when a contract changes.
- Verify CORS, credentials, base URLs, environment variables, and deployment-time configuration when wiring browser code to Go services.

## Expert Review Stance

When asked to review code, lead with correctness, data races, goroutine leaks, API incompatibilities, security issues, accessibility regressions, cache invalidation bugs, hydration/rendering bugs, performance cliffs, and missing tests. Cite file and line references when available. Keep style preferences secondary unless they affect maintainability.

