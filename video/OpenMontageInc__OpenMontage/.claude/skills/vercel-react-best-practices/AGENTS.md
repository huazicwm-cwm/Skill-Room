# React Best Practices

**Version 1.0.0** · Vercel Engineering · January 2026

Performance guide for agents and LLMs maintaining, generating, or refactoring
React and Next.js code (humans may use it too; guidance is optimized for
automation and consistency). 66 rules in 8 categories, ordered by impact:
critical (waterfalls, bundle size) down to incremental (advanced patterns).
Apply in priority order; code patterns for every rule are in the detail files
at the end, and full upstream incorrect/correct examples live in this skill's
`rules/` directory, one file per rule.

## 1. Eliminating Waterfalls — CRITICAL

Waterfalls are the #1 performance killer: each sequential `await` adds full
network latency.

- **1.1 Defer await until needed (HIGH).** Move `await` into the branch that
  uses it; do cheap early returns first (e.g. check the resource exists before
  fetching permissions). Best when the skipped branch is frequent or the
  deferred call is expensive.
- **1.2 Dependency-based parallelization (CRITICAL, 2–10×).** With partial
  dependencies use `better-all` (`all({ user, config, profile })`, profile
  awaiting `this.$.user`) so each task starts at the earliest moment; or chain
  promises manually and `Promise.all` at the end.
- **1.3 Prevent waterfall chains in API routes (CRITICAL, 2–10×).** In API
  routes and Server Actions start independent operations immediately, await
  late (`const sessionPromise = auth()` before awaiting anything).
- **1.4 `Promise.all()` for independent operations (CRITICAL, 2–10×).**
  No interdependencies means concurrent execution: 3 round trips become 1.
- **1.5 Strategic Suspense boundaries (HIGH).** Don't await data before
  returning layout JSX; wrap the data component in `<Suspense>` so chrome
  paints first, or share one un-awaited promise across components via `use()`.
  Skip when data drives layout, is SEO-critical above the fold, is small/fast,
  or layout shift matters more than first paint.

## 2. Bundle Size Optimization — CRITICAL

Initial bundle size drives Time to Interactive and Largest Contentful Paint.

- **2.1 Avoid barrel file imports (CRITICAL).** Barrel entry points can
  re-export up to 10,000 modules and cost 200–800ms per import (dev and cold
  starts; e.g. lucide-react loads 1,583 modules, ~2.8s extra dev; MUI 2,225,
  ~4.2s). Tree-shaking doesn't help when the library is external, and bundling
  it slows builds. Next.js 13.5+: keep standard imports and let
  `optimizePackageImports` rewrite them (preserves types/autocomplete).
  Elsewhere import subpaths directly (`@mui/material/Button`), but verify the
  subpath ships `.d.ts` — lucide-react deep imports are implicit `any` and
  break `strict`. Reported gains: 15–70% faster dev boot, 28% faster builds,
  40% faster cold starts, faster HMR. Commonly affected: `lucide-react`,
  `@mui/material`, `@mui/icons-material`, `@tabler/icons-react`, `react-icons`,
  `@headlessui/react`, `@radix-ui/react-*`, `lodash`, `ramda`, `date-fns`,
  `rxjs`, `react-use`.
- **2.2 Conditional module loading (HIGH).** Load large data/modules only when
  the feature activates; guard with `typeof window !== 'undefined'` to keep
  them out of the SSR bundle.
- **2.3 Defer non-critical third-party libraries (MEDIUM).** Analytics,
  logging, error tracking load after hydration via `next/dynamic` with
  `ssr: false`.
- **2.4 Dynamic imports for heavy components (CRITICAL).** `next/dynamic`
  anything large not needed on initial render (e.g. Monaco, ~300KB).
- **2.5 Preload based on user intent (MEDIUM).** Warm heavy bundles on
  hover/focus or when a feature flag enables them; same `typeof window` guard.

## 3. Server-Side Performance — HIGH

- **3.1 Authenticate Server Actions like API routes (CRITICAL).** `"use server"`
  functions are public endpoints. Verify authentication and authorization
  inside each action — never rely only on middleware, layout, or page checks.
  Next.js docs: "Treat Server Actions with the same security considerations as
  public-facing API endpoints, and verify if the user is allowed to perform a
  mutation." Order: validate input, authenticate, authorize, mutate.
- **3.2 Avoid duplicate serialization in RSC props (LOW).** RSC serialization
  deduplicates by object reference, not value; `.toSorted()`/`.filter()`/
  `.map()`/`.slice()`/spread and `{...obj}`/`Object.assign()`/
  `structuredClone()`/JSON round-trips create new references and re-serialize.
  Primitive arrays duplicate fully (high impact), object arrays only their
  structure. Send the
  original once and transform on the client, unless the transform is expensive
  or the client doesn't need the original.
- **3.3 Cross-request LRU caching (HIGH).** `React.cache()` lasts one request;
  for data reused across sequential requests use an LRU cache (e.g.
  `lru-cache`, max 1000, 5-minute TTL). Especially effective on Vercel Fluid
  Compute (shared instance); in isolated serverless, use Redis instead.
- **3.4 Hoist static I/O to module level (HIGH).** Fonts, logos, config,
  templates for route handlers/OG images load once at import, not per request.
  Not for per-user assets, runtime-changing files (use TTL caching), huge
  in-memory files, or sensitive data. Fluid Compute keeps them warm; plain
  serverless re-runs module code per cold start.
- **3.5 Minimize serialization at RSC boundaries (HIGH).** Everything crossing
  server→client is serialized into the response. Pass only fields the client
  uses (`name={user.name}`, not a 50-field `user`).
- **3.6 Parallel data fetching with composition (CRITICAL).** RSC trees execute
  sequentially; make fetching components siblings (or pass one as `children`)
  so Header and Sidebar fetch simultaneously instead of parent-then-child.
- **3.7 Parallel nested data fetching (CRITICAL).** Chain each item's dependent
  fetch inside its own promise (`getChat(id).then(c => getUser(c.author))`) so
  one slow item doesn't block the other 99.
- **3.8 Per-request deduplication with `React.cache()` (MEDIUM).** Dedupes
  auth/DB/heavy work within a request. It compares arguments with `Object.is`,
  so inline object arguments always miss — pass primitives or the same
  reference. Next.js already memoizes `fetch`; `cache()` is for DB queries,
  auth, filesystem, and other non-fetch work.
- **3.9 Use `after()` for non-blocking operations (MEDIUM).** Logging,
  analytics, audit, notifications, cache invalidation, cleanup run after the
  response. Runs even if the response fails/redirects; works in Server
  Actions, Route Handlers, and Server Components.

## 4. Client-Side Data Fetching — MEDIUM-HIGH

- **4.1 Deduplicate global event listeners (LOW).** Share one listener across
  instances via `useSWRSubscription` plus a module-level callback registry.
- **4.2 Passive event listeners (MEDIUM).** `{ passive: true }` on touch/wheel
  listeners so scrolling doesn't wait on `preventDefault()` checks; omit only
  for custom swipe/zoom that needs `preventDefault()`.
- **4.3 SWR for automatic deduplication (MEDIUM-HIGH).** `useSWR` shares one
  request across instances with caching/revalidation; an immutable variant
  (e.g. a project `useImmutableSWR` wrapper) for static data, `useSWRMutation`
  for mutations.
- **4.4 Version and minimize localStorage data (MEDIUM).** Version keys
  (`userConfig:v2`), store only needed fields (never tokens/PII/internal
  flags), migrate old versions explicitly, and always wrap in try-catch —
  storage throws in private browsing, over quota, or when disabled.

## 5. Re-render Optimization — MEDIUM

If React Compiler is enabled it auto-memoizes and hoists static JSX, making
manual `memo()`/`useMemo()` largely unnecessary (5.6, 5.9, 6.3); functional
setState (5.11) is still recommended for correctness.

- **5.1 Calculate derived state during rendering (MEDIUM).** Anything
  computable from props/state is derived in render, not stored in state and
  synced by effect; prefer derived values or keyed resets over
  set-state-in-effect on prop changes.
- **5.2 Defer state reads to usage point (MEDIUM).** Don't subscribe to
  `searchParams`/localStorage if only read inside a callback; read on demand
  (`new URLSearchParams(window.location.search)`).
- **5.3 No `useMemo` for simple primitive expressions (LOW-MEDIUM).** For a
  few logical/arithmetical operators returning a boolean, number, or string,
  hook and dependency comparison can cost more than the expression.
- **5.4 Don't define components inside components (HIGH).** A new component
  type every render forces full remount: state/DOM destroyed, effects re-run,
  inputs lose focus, animations restart, scroll resets. Hoist and pass props.
- **5.5 Extract default non-primitive parameters to constants (MEDIUM).** A
  memoized component whose optional array/object/function prop defaults inline
  breaks memoization; default to a module constant (e.g. `NOOP`).
- **5.6 Extract to memoized components (MEDIUM).** Put expensive work in a
  memoized child so a parent's early return (loading skeleton) skips it.
- **5.7 Narrow effect dependencies (LOW).** Depend on primitives (`user.id`,
  not `user`); derive booleans outside the effect (`isMobile = width < 768`)
  so it runs on transitions, not every pixel.
- **5.8 Interaction logic in event handlers (MEDIUM).** Submit/click/drag side
  effects belong in the handler, not modeled as state + effect (which re-runs
  on unrelated changes and can duplicate the action).
- **5.9 Split combined hook computations (MEDIUM).** Independent tasks with
  different dependencies get separate hooks (filter vs. sort; analytics vs.
  document title), so one change doesn't recompute all.
- **5.10 Subscribe to derived state (MEDIUM).** Subscribe to the boolean
  (`useMediaQuery('(max-width: 767px)')`), not the continuous width.
- **5.11 Functional setState updates (MEDIUM).** When the next value depends on
  the current one, `setItems(curr => [...curr, ...newItems])`: stable
  callbacks, no stale closures, fewer dependencies. Direct updates are fine
  for static or prop-derived values.
- **5.12 Lazy state initialization (MEDIUM).** `useState(() => expensive())`
  for localStorage/sessionStorage reads, index building, DOM reads, heavy
  transforms;
  unnecessary for primitives, direct prop values, and cheap literals.
- **5.13 Transitions for non-urgent updates (MEDIUM).** Wrap frequent
  non-urgent updates (scroll position) in `startTransition`.
- **5.14 `useDeferredValue` for expensive derived renders (MEDIUM).** Keep
  input responsive while filtering/searching large lists; memoize the
  computation on the deferred value, and dim stale results
  (`query !== deferredQuery`).
- **5.15 `useRef` for transient values (MEDIUM).** Frequently changing values
  that shouldn't re-render (mouse tracking, intervals, flags) live in refs,
  with direct DOM updates where needed; state is for UI.

## 6. Rendering Performance — MEDIUM

- **6.1 Animate the SVG wrapper, not the SVG (LOW).** Many browsers don't
  GPU-accelerate CSS animations on SVG elements; wrap in a `<div>` and animate
  that (transforms, opacity, translate, scale, rotate).
- **6.2 `content-visibility` for long lists (HIGH).**
  `content-visibility: auto; contain-intrinsic-size: 0 80px` defers off-screen
  layout/paint (~990 of 1000 messages skipped, ~10× faster initial render).
- **6.3 Hoist static JSX elements (LOW).** Module-level constants, especially
  large static SVGs (React Compiler does this automatically).
- **6.4 Optimize SVG precision (LOW).** ~1 decimal place depending on viewBox;
  automate with `npx svgo --precision=1 --multipass`.
- **6.5 Prevent hydration mismatch without flickering (MEDIUM).** For
  rendering that depends on client storage (localStorage, cookies; theme,
  preferences, auth), inject a synchronous inline script that sets the DOM before hydration — avoids both
  SSR crashes (`localStorage` undefined) and post-hydration flash.
- **6.6 Suppress expected hydration mismatches (LOW-MEDIUM).**
  `suppressHydrationWarning` only for known server/client differences (dates,
  locale formatting, random IDs); never to hide real bugs.
- **6.7 `Activity` component for show/hide (MEDIUM).**
  `<Activity mode={isOpen ? 'visible' : 'hidden'}>` preserves state/DOM of
  expensive frequently-toggled components.
- **6.8 `defer` or `async` on script tags (HIGH).** Bare scripts block parsing.
  `defer`: parallel download, ordered execution after parsing (DOM/other-script
  dependencies). `async`: executes when ready, unordered (analytics). In
  Next.js prefer `next/script` strategies (`afterInteractive`,
  `beforeInteractive`).
- **6.9 Explicit conditional rendering (LOW).** Ternary, not `&&`, when the
  condition can be `0`/`NaN` and would render as text.
- **6.10 React DOM resource hints (HIGH).** `prefetchDNS` (domain you'll use),
  `preconnect` (API/CDN you'll hit immediately), `preload` (critical current
  resource), `preloadModule` (likely next navigation), `preinit` (stylesheet/
  script to evaluate early), `preinitModule` (same for ES modules). Useful in
  Server Components to start loading before HTML arrives.
- **6.11 `useTransition` over manual loading states (LOW).** Built-in
  `isPending`, resets even on throw, new transitions interrupt old ones;
  update the input immediately, fetch inside the transition.

## 7. JavaScript Performance — LOW-MEDIUM

Micro-optimizations for hot paths.

- **7.1 Avoid layout thrashing (MEDIUM).** Never interleave style writes with
  layout reads (`offsetWidth`, `getBoundingClientRect()`, `getComputedStyle()`
  force synchronous reflow). Batch reads, batch writes; prefer CSS classes
  over inline styles.
- **7.2 Index maps for repeated lookups (LOW-MEDIUM).** Repeated `.find()` by
  key becomes a `Map` built once (1000 orders × 1000 users: 1M ops → 2K).
- **7.3 Cache property access in loops (LOW-MEDIUM).** Hoist deep property
  chains and `arr.length` out of hot loops.
- **7.4 Cache repeated function calls (MEDIUM).** Module-level `Map` cache
  (works in utilities/handlers, not just components); single-value caches need
  explicit invalidation (e.g. on auth change).
- **7.5 Cache Storage API calls (LOW-MEDIUM).** `localStorage`,
  `sessionStorage`, `document.cookie` are synchronous and expensive; cache
  reads in a Map, keep writes in sync, invalidate on `storage` events and
  visibility changes if values can change externally.
- **7.6 Combine multiple array iterations (LOW-MEDIUM).** One loop instead of
  chained `filter`/`map` passes.
- **7.7 `requestIdleCallback` for non-critical work (MEDIUM).** Analytics,
  persistence, prefetch, lazy init, chunked processing (`deadline.timeRemaining()`,
  <50ms chunks), with `timeout` when work must eventually run and a
  `setTimeout` fallback. Not for feedback, rendering, or time-sensitive work.
- **7.8 Early length check for array comparisons (MEDIUM-HIGH).** Different
  lengths can't be equal; check before sorting/joining/deep-comparing, compare
  with `toSorted()` copies and early exit, never mutate inputs.
- **7.9 Early return from functions (LOW-MEDIUM).** Return as soon as the
  result is determined instead of scanning everything.
- **7.10 Hoist RegExp creation (LOW-MEDIUM).** Module scope or `useMemo`
  (escape user input); remember `/g` regexes carry mutable `lastIndex`.
- **7.11 `flatMap` to map and filter in one pass (LOW-MEDIUM).** Replaces
  `.map(...).filter(Boolean)` and its intermediate array.
- **7.12 Loop for min/max instead of sort (LOW).** Single O(n) pass;
  `Math.min(...arr)` spread only for small arrays (limits roughly 124k in
  Chrome 143, 638k in Safari 18).
- **7.13 `Set`/`Map` for O(1) lookups (LOW-MEDIUM).** Membership tests against
  a `Set`, not `array.includes` in a loop.
- **7.14 `toSorted()` instead of `sort()` (MEDIUM-HIGH).** `sort()` mutates
  props/state in place, breaking React's immutability model and causing stale
  closures. `toSorted` (Chrome 110+, Safari 16+, Firefox 115+, Node 20+;
  fallback `[...items].sort(...)`); siblings `toReversed`, `toSpliced`, `with`.

## 8. Advanced Patterns — LOW

- **8.1 Initialize app once, not per mount (LOW-MEDIUM).** App-wide init behind
  a module-level guard or in the entry module; `useEffect([])` re-runs on
  remount and twice in dev.
- **8.2 Store event handlers in refs (LOW).** Keep subscriptions stable when
  callbacks change; on latest React the given implementation uses
  `useEffectEvent` for the same pattern.
- **8.3 `useEffectEvent` for stable callback refs (LOW).** Read latest values
  in callbacks without adding them to dependency arrays — no effect re-runs,
  no stale closures.

## References

- https://react.dev · https://nextjs.org · https://swr.vercel.app
- https://github.com/shuding/better-all (1.2) ·
  https://github.com/isaacs/node-lru-cache (3.3)
- https://vercel.com/blog/how-we-optimized-package-imports-in-next-js (2.1) ·
  https://vercel.com/blog/how-we-made-the-vercel-dashboard-twice-as-fast (7.4)
- https://vercel.com/docs/fluid-compute (3.3, 3.4) ·
  https://react.dev/learn/react-compiler (5.6, 5.9, 5.11, 6.3)
- Per-rule: https://nextjs.org/docs/app/guides/authentication (3.1),
  https://nextjs.org/docs/app/api-reference/functions/after (3.9),
  https://react.dev/reference/react/cache (3.8),
  https://react.dev/learn/you-might-not-need-an-effect (5.1, 8.1),
  https://react.dev/learn/removing-effect-dependencies (5.8),
  https://react.dev/reference/react/useDeferredValue (5.14),
  https://react.dev/reference/react-dom#resource-preloading-apis (6.10),
  https://react.dev/reference/react/useTransition (6.11),
  https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script#defer (6.8),
  https://csstriggers.com/ and
  https://gist.github.com/paulirish/5d52fb081b3570c81e3a (7.1),
  https://jsfiddle.net/qw1jabsx/4/ for spread limits (7.12).

## Detail Files

Condensed code patterns (incorrect→correct) for every rule, split by section.
Open with `muse.read` when implementing or reviewing a specific rule:

- `~/workspace/custom-skills/video/vercel-react-best-practices-patterns-async-bundle-server.md`
  — sections 1–3: waterfalls, bundle, server patterns.
- `~/workspace/custom-skills/video/vercel-react-best-practices-patterns-client-rerender-rendering.md`
  — sections 4–6: client fetching, re-render, rendering patterns.
- `~/workspace/custom-skills/video/vercel-react-best-practices-patterns-js-advanced.md`
  — sections 7–8: JavaScript and advanced patterns.

Full upstream examples, one file per rule, are in this skill's `rules/`
directory next to this file (e.g. `rules/async-defer-await.md`,
`rules/server-hoist-static-io.md`); `SKILL.md` in the same directory is the
loadable entry point.
