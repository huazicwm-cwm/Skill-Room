# Vercel React Best Practices — code patterns: client, re-render, rendering

Condensed incorrect→correct patterns for sections 4–6 of
the `vercel-react-best-practices/AGENTS.md` in OpenMontageInc__OpenMontage
(both the `.agents` and `.claude` copies; Vercel Engineering v1.0.0,
January 2026). Full upstream examples live in each copy's sibling `rules/`
directory, one file per rule.

## 4. Client-Side Data Fetching

**4.1 Deduplicate global listeners.** Module-level `Map<key, Set<callback>>`
plus one `useSWRSubscription('global-keydown', ...)` that registers the single
`window.addEventListener('keydown', handler)` and fans out to the callbacks;
each hook instance only adds/removes its callback in the Map.

**4.2 Passive listeners.**

```ts
document.addEventListener('touchstart', handleTouch, { passive: true })
document.addEventListener('wheel', handleWheel, { passive: true })
```

**4.3 SWR.**

```tsx
const { data: users } = useSWR('/api/users', fetcher)              // shared, deduped
const { data } = useImmutableSWR('/api/config', fetcher)           // project wrapper, immutable data
const { trigger } = useSWRMutation('/api/user', updateUser)        // mutations
```

**4.4 Versioned, minimal localStorage.** Keys like `userConfig:v2`; save/load
wrapped in try-catch; migrate by reading `userConfig:v1`, mapping fields
(`darkMode`→`theme: 'dark'|'light'`, `lang`→`language`), saving v2, removing
v1. From a 20+-field server object store only e.g. `theme` and `notifications`.

## 5. Re-render Optimization

**5.1 Derive during render.** `const fullName = firstName + ' ' + lastName`,
not state + effect setting it.

**5.2 Defer state reads.** In the click handler:
`new URLSearchParams(window.location.search).get('ref')` instead of
subscribing with `useSearchParams()`.

**5.3 No useMemo for simple primitives.**
`const isLoading = user.isLoading || notifications.isLoading`.

**5.4 No components inside components.** Hoist `Avatar`/`Stats` out and pass
`src`/`theme`/`followers`/`posts` as props.

**5.5 Stable defaults for memoized components.**

```tsx
const NOOP = () => {}
const UserAvatar = memo(function UserAvatar({ onClick = NOOP }: { onClick?: () => void }) { /* ... */ })
```

**5.6 Memoized child for early return.** Parent returns `<Skeleton />` when
loading before rendering `<UserAvatar user={user} />`, so `computeAvatarId`
never runs.

**5.7 Narrow effect deps.** `[user.id]` not `[user]`; derive
`const isMobile = width < 768` and depend on `[isMobile]`.

**5.8 Logic in handlers.** `handleSubmit() { post('/api/register'); showToast(...) }`,
not `submitted` state + effect watching it (and `theme`).

**5.9 Split combined hooks.** Separate `useMemo` for filtering
(`[products, category]`) and sorting (`[filteredProducts, sortOrder]`);
separate effects for page-view analytics (`[pathname]`) and `document.title`
(`[pageTitle]`).

**5.10 Derived subscription.** `useMediaQuery('(max-width: 767px)')` instead
of a continuously updating `useWindowWidth()`.

**5.11 Functional setState.**

```tsx
const addItems = useCallback((newItems: Item[]) => setItems(curr => [...curr, ...newItems]), [])
const removeItem = useCallback((id: string) => setItems(curr => curr.filter(i => i.id !== id)), [])
```

**5.12 Lazy init.** `useState(() => buildSearchIndex(items))`;
`useState(() => { const s = localStorage.getItem('settings'); return s ? JSON.parse(s) : {} })`.

**5.13 Transitions.** `startTransition(() => setScrollY(window.scrollY))` in a
passive scroll listener.

**5.14 useDeferredValue.**

```tsx
const deferredQuery = useDeferredValue(query)
const filtered = useMemo(() => items.filter(i => fuzzyMatch(i, deferredQuery)), [items, deferredQuery])
const isStale = query !== deferredQuery // e.g. dim results to opacity 0.7
```

**5.15 useRef for transient values.** Track `lastXRef.current` on mousemove
and set `dotRef.current.style.transform` directly; no re-render.

## 6. Rendering Performance

**6.1 Animate the wrapper.** `<div className="animate-spin"><svg …/></div>`,
not the `<svg>` itself.

**6.2 content-visibility.**

```css
.message-item { content-visibility: auto; contain-intrinsic-size: 0 80px; }
```

**6.3 Hoist static JSX.** `const loadingSkeleton = <div className="animate-pulse h-20 bg-gray-200" />`
at module level; render `{loading && loadingSkeleton}`.

**6.4 SVG precision.** `M 10.3 20.8 L 30.9 40.2`, automated with
`npx svgo --precision=1 --multipass icon.svg`.

**6.5 No-flicker hydration.** Render `<div id="theme-wrapper">`, then a
synchronous inline script (via `dangerouslySetInnerHTML`, try-catch inside)
that reads `localStorage.getItem('theme')` and sets the element's class
before React hydrates.

**6.6 Expected mismatches only.**
`<span suppressHydrationWarning>{new Date().toLocaleString()}</span>`.

**6.7 Activity.** `<Activity mode={isOpen ? 'visible' : 'hidden'}><ExpensiveMenu /></Activity>`.

**6.8 Scripts.** Next.js: `<Script src="…" strategy="afterInteractive" />` for
analytics, `strategy="beforeInteractive"` for utilities; raw tags get `defer`
(DOM/order-dependent) or `async` (independent).

**6.9 Explicit conditionals.** `{count > 0 ? <span className="badge">{count}</span> : null}`,
never `{count && …}` when count can be 0.

**6.10 Resource hints.**

```tsx
import { preconnect, prefetchDNS, preload, preinit, preloadModule } from 'react-dom'
prefetchDNS('https://analytics.example.com')
preconnect('https://api.example.com')
preload('/fonts/inter.woff2', { as: 'font', type: 'font/woff2', crossOrigin: 'anonymous' })
preinit('/styles/critical.css', { as: 'style' })
// on hover: preloadModule('/dashboard.js', { as: 'script' })
```

**6.11 useTransition loading.**

```tsx
const [isPending, startTransition] = useTransition()
const handleSearch = (value: string) => {
  setQuery(value) // input updates immediately
  startTransition(async () => { setResults(await fetchResults(value)) })
}
// render {isPending && <Spinner />}
```
