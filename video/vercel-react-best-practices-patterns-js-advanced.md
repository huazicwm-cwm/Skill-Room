# Vercel React Best Practices — code patterns: JavaScript, advanced

Condensed incorrect→correct patterns for sections 7–8 of
the `vercel-react-best-practices/AGENTS.md` in OpenMontageInc__OpenMontage
(both the `.agents` and `.claude` copies; Vercel Engineering v1.0.0,
January 2026). Full upstream examples live in each copy's sibling `rules/`
directory, one file per rule.

## 7. JavaScript Performance

**7.1 Layout thrashing.** Batch style writes, read layout once after; better,
toggle a CSS class (`className={isHighlighted ? 'highlighted-box' : ''}`)
instead of setting `style.width` then reading `offsetWidth` interleaved.

**7.2 Index maps.**

```ts
const userById = new Map(users.map(u => [u.id, u]))
return orders.map(order => ({ ...order, user: userById.get(order.userId) }))
```

**7.3 Cache property access.** Hoist `const value = obj.config.settings.value`
and `const len = arr.length` out of the loop.

**7.4 Cache repeated calls.**

```ts
const slugifyCache = new Map<string, string>()
function cachedSlugify(text: string): string {
  if (slugifyCache.has(text)) return slugifyCache.get(text)!
  const result = slugify(text); slugifyCache.set(text, result); return result
}
// single value: let isLoggedInCache: boolean | null = null, cleared in onAuthChange()
```

**7.5 Cache storage reads.** Map-backed `getLocalStorage`/`setLocalStorage`
keeping cache in sync on write; cookie cache via
`Object.fromEntries(document.cookie.split('; ').map(c => c.split('=')))`.
Invalidate on `storage` events and on `visibilitychange` to visible.

**7.6 Combine iterations.** One `for…of` pushing into `admins`/`testers`/
`inactive` instead of three `filter` passes.

**7.7 requestIdleCallback.**

```ts
requestIdleCallback(() => analytics.track('search', { query }))
requestIdleCallback(() => analytics.track('page_view', { path: location.pathname }), { timeout: 2000 })
// chunking: process while deadline.timeRemaining() > 0, re-schedule if items remain
const scheduleIdleWork = window.requestIdleCallback ?? ((cb: () => void) => setTimeout(cb, 1))
```

**7.8 Length check first.**

```ts
if (current.length !== original.length) return true
const a = current.toSorted(), b = original.toSorted()
for (let i = 0; i < a.length; i++) if (a[i] !== b[i]) return true
return false
```

**7.9 Early return.** Return `{ valid: false, error: 'Email required' }` on
first failure instead of flagging and scanning all users.

**7.10 Hoist RegExp.** Module-level `const EMAIL_REGEX = /^[^\s@]+@[^\s@]+\.[^\s@]+$/`;
query-dependent patterns memoized with escaped input:
`useMemo(() => new RegExp('(' + escapeRegex(query) + ')', 'gi'), [query])`.
Beware `/g` `lastIndex`: `/foo/g` tests true, then false, alternating.

**7.11 flatMap.**

```ts
const userNames = users.flatMap(u => u.isActive ? [u.name] : [])
const emails = responses.flatMap(r => r.success ? [r.data.email] : [])
const numbers = strings.flatMap(s => { const n = parseInt(s, 10); return isNaN(n) ? [] : [n] })
```

**7.12 Loop min/max.** Single pass tracking `latest`/`oldest`/`newest`,
returning `null` for empty input; `Math.min(...numbers)` only for small arrays.

**7.13 Set lookups.** `const allowedIds = new Set([...]); items.filter(i => allowedIds.has(i.id))`.

**7.14 Immutable sort.** `users.toSorted((a, b) => a.name.localeCompare(b.name))`
inside `useMemo`; fallback `[...items].sort(...)`. Siblings: `toReversed()`,
`toSpliced()`, `with()`.

## 8. Advanced Patterns

**8.1 Init once.**

```tsx
let didInit = false
function Comp() {
  useEffect(() => {
    if (didInit) return
    didInit = true
    loadFromStorage(); checkAuthToken()
  }, [])
}
```

**8.2 / 8.3 Stable handlers with useEffectEvent.** (8.2 is titled "store
handlers in refs"; its code and 8.3 both use `useEffectEvent`.)

```tsx
import { useEffectEvent } from 'react'
function useWindowEvent(event: string, handler: (e: Event) => void) {
  const onEvent = useEffectEvent(handler)
  useEffect(() => {
    window.addEventListener(event, onEvent)
    return () => window.removeEventListener(event, onEvent)
  }, [event]) // no re-subscribe when handler changes
}
// debounce: const onSearchEvent = useEffectEvent(onSearch);
// effect depends only on [query], timeout calls onSearchEvent(query)
```
