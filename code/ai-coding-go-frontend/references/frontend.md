# Frontend Expert Reference

## Discovery

- Inspect `package.json`, lockfile, framework config, router, rendering mode, state management, API client, component library, design tokens, test setup, and build scripts before editing.
- Identify whether the app is React, Next.js, Vue, Nuxt, Svelte, SvelteKit, Astro, Remix, plain Vite, or another framework, then follow that framework's local conventions.
- Determine where state belongs: URL, server cache, form state, component state, global store, browser storage, or backend.
- Prefer existing components, hooks/composables, stores, API wrappers, validation helpers, icons, CSS strategy, and form libraries.
- Check responsive layouts, accessibility patterns, SSR constraints, and performance budgets before adding UI.

## Use Frontend Platform Strengths

- Prefer semantic HTML, native form controls, browser validation, CSS layout, and platform APIs before JavaScript-heavy custom behavior.
- Use modern CSS deliberately: grid/flex, container queries, logical properties, custom properties, `clamp` for spacing when appropriate, media queries, sticky positioning, and reduced-motion queries.
- Use browser APIs when they fit: `AbortController`, `URLSearchParams`, `IntersectionObserver`, `ResizeObserver`, `Intl`, `FormData`, `structuredClone`, Web Storage, History API, Clipboard, and Streams.
- Respect the rendering model: network waterfalls, hydration, suspense/loading states, layout shifts, compositing, focus, scroll restoration, and cache invalidation are product behavior.
- Keep bundle size visible. Prefer code splitting, lazy routes, tree-shakeable imports, and native capabilities over large libraries for small tasks.

## TypeScript and Data Modeling

- Preserve type safety. Avoid `any` unless the surrounding code already accepts it and the alternative would be noisy or misleading.
- Model domain states as discriminated unions when UI behavior differs by status.
- Keep API DTOs, domain models, and view models distinct when transformation clarifies nullability, formatting, permissions, or derived fields.
- Use `unknown` for untrusted data until validated.
- Use schema validation libraries already present in the repo, such as Zod, Valibot, Yup, or generated schemas.
- Prefer `satisfies`, literal unions, readonly data, and narrow types for config and variant maps.
- Avoid type assertions that bypass real uncertainty. If asserting, make the runtime invariant obvious nearby.

## Framework Patterns

- React:
  - Use stable keys from data, not array indexes, when order can change.
  - Memoize only for real performance or referential-stability needs.
  - Keep effect dependencies correct. If an effect is hard to express, reconsider the data flow.
  - Clean up timers, subscriptions, observers, and in-flight requests.
  - Prefer framework data fetching or query libraries over ad hoc fetch-in-effect when the app already has them.

- Next.js / Remix / SSR frameworks:
  - Keep server/client boundaries explicit.
  - Avoid browser-only APIs in server code.
  - Consider caching, revalidation, streaming, redirects, cookies, headers, and server actions/loaders as part of the design.
  - Prevent hydration mismatches from dates, randomness, locale formatting, theme state, or client-only layout measurements.

- Vue / Nuxt:
  - Use refs/reactive/computed/watch with clear ownership.
  - Avoid deep watchers unless necessary.
  - Keep composables focused and cleanup side effects.
  - Respect Nuxt server/client plugin boundaries and route data conventions.

- Svelte / SvelteKit:
  - Use stores and reactive declarations where they reduce boilerplate.
  - Keep load functions, actions, and invalidation behavior aligned with routing.
  - Avoid hidden side effects in reactive statements.

## State, Data Fetching, and Caching

- Derive state instead of duplicating it. Avoid storing values that can be computed from props, URL, query cache, or form state.
- Keep server state in the existing query/cache layer when present: TanStack Query, SWR, Apollo, Relay, RTK Query, framework loaders, or generated clients.
- Keep client-only state local until sharing is truly needed.
- Use optimistic updates only when rollback behavior is clear.
- Prevent duplicate submissions and stale UI after mutations. Invalidate or update caches according to the repo's data-fetching library.
- Handle loading, success, empty, error, retry, disabled, unauthorized, and partial-data states explicitly.
- Use abort/cancellation or stale-response guards for fast-changing inputs and route transitions.

## API Integration

- Use the existing HTTP client, base URL configuration, auth headers, interceptors, query cache, and error normalization.
- Keep request and response types close to the API layer or generated from schemas when the repo already does that.
- For Go backends, verify JSON field names, nullable fields, enum values, time formats, pagination shape, status codes, and error envelopes.
- Handle validation errors at field level when the backend returns enough detail.
- Treat auth, CSRF, CORS, cookies, credentials mode, and token refresh as part of the integration, not afterthoughts.

## UX, Accessibility, and Design Systems

- Build the actual workflow first, not marketing scaffolding.
- Reuse design-system components and tokens before creating new primitives.
- Use semantic elements, labels, fieldsets, headings, alt text, focus management, and keyboard interaction before ARIA. Add ARIA only to fill semantic gaps.
- Maintain visible focus states, sufficient contrast, target sizes, and reduced-motion behavior.
- Make responsive behavior intentional at mobile, tablet, and desktop sizes.
- Reserve modals for blocking decisions. Prefer inline validation and progressive disclosure for routine forms.
- Prevent layout shifts by giving fixed-format elements stable dimensions.
- Do not let button labels, table cells, badges, or cards overflow their containers.
- For data-heavy apps, prioritize scanning, density, sorting/filtering, sticky headers, empty states, bulk actions, and recoverable errors.

## Performance

- Consider user-perceived performance first: time to useful content, interaction latency, layout stability, and network waterfalls.
- Avoid unnecessary re-renders by fixing state ownership, keys, context scope, and derived data before adding memoization.
- Split code by route or heavy feature. Lazy-load heavy editors, charts, maps, syntax highlighters, and media tooling.
- Optimize images with correct dimensions, formats, lazy loading, priority hints, and responsive sources according to framework support.
- Virtualize only large lists/tables where DOM size is the bottleneck and accessibility remains acceptable.
- Avoid layout thrashing: batch DOM reads/writes and use observers instead of polling where possible.
- Watch bundle output when adding dependencies or importing icon/chart/date libraries.

## Security

- Treat all server data and URL/search params as untrusted until validated or encoded.
- Avoid `dangerouslySetInnerHTML` / raw HTML unless sanitized with an established sanitizer.
- Keep secrets out of client bundles. Verify environment variable prefixes in Vite/Next/Nuxt.
- Preserve CSRF protections and same-site cookie assumptions.
- Avoid leaking tokens in logs, query strings, localStorage, or error messages.

## Testing and Validation

- Use the repo's scripts. Common names: `lint`, `typecheck`, `test`, `test:unit`, `test:e2e`, `build`, `format`.
- Add unit tests for stateful logic and component tests for user-visible behavior when the repo has a test harness.
- Prefer Testing Library-style assertions around accessible roles, labels, and visible behavior.
- For routing, forms, permissions, and API integrations, include failure and empty states, not only the happy path.
- For visual changes, run the dev server and inspect relevant viewport sizes when practical.
- Useful commands:

```powershell
npm run lint
npm run typecheck
npm test
npm run build
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

## Common Failure Checks

- UI assumes backend fields are always present when they are optional or nullable.
- Mutations update the backend but leave cached lists/detail views stale.
- Effects refetch in loops or run with stale closures.
- Event handlers fire during render instead of on user action.
- Browser-only APIs execute during SSR.
- Hydration mismatches from time, random IDs, theme, locale, or layout measurements.
- Hidden buttons/inputs are unreachable by keyboard or screen readers.
- Loading skeletons, spinners, or empty states obscure actionable errors.
- Large dependencies added for small platform-native tasks.
- Layout works at one viewport but overflows or overlaps at another.

