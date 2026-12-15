# Vercel React Best Practices — code patterns: waterfalls, bundle, server

Condensed incorrect→correct patterns for sections 1–3 of
the `vercel-react-best-practices/AGENTS.md` in OpenMontageInc__OpenMontage
(both the `.agents` and `.claude` copies; Vercel Engineering v1.0.0,
January 2026). Full upstream examples live in each copy's sibling `rules/`
directory, one file per rule.

## 1. Eliminating Waterfalls

**1.1 Defer await.** Fetch inside the branch that uses it; check cheap early
returns first.

```ts
if (skipProcessing) return { skipped: true }
const userData = await fetchUserData(userId) // only when needed
// likewise: getResource() → if (!resource) 404 → fetchPermissions() → 403 check
```

**1.2 Dependency parallelization.** Partial dependencies: `better-all`, or
chain manually.

```ts
import { all } from 'better-all'
const { user, config, profile } = await all({
  async user() { return fetchUser() },
  async config() { return fetchConfig() },
  async profile() { return fetchProfile((await this.$.user).id) }
})
// no-dep alternative:
const userPromise = fetchUser()
const profilePromise = userPromise.then(u => fetchProfile(u.id))
const [user, config, profile] = await Promise.all([userPromise, fetchConfig(), profilePromise])
```

**1.3 API routes.** Start promises immediately, await late.

```ts
const sessionPromise = auth()
const configPromise = fetchConfig()
const session = await sessionPromise
const [config, data] = await Promise.all([configPromise, fetchData(session.user.id)])
```

**1.4 Independent operations.**

```ts
const [user, posts, comments] = await Promise.all([fetchUser(), fetchPosts(), fetchComments()])
```

**1.5 Suspense.** Wrapper renders now; only the data component waits. Or start
the fetch un-awaited and share the promise.

```tsx
<Suspense fallback={<Skeleton />}><DataDisplay /></Suspense>
async function DataDisplay() { const data = await fetchData(); return <div>{data.content}</div> }
// shared promise: const dataPromise = fetchData() in parent (no await),
// children unwrap with use(dataPromise) — one fetch, both wait together.
```

## 2. Bundle Size

**2.1 Barrel imports.** Next.js 13.5+: keep `import { Check } from 'lucide-react'`
and let `optimizePackageImports` rewrite it. Non-Next: import subpaths
(`@mui/material/Button`). Verify deep paths ship `.d.ts` first — lucide-react
deep imports are implicit `any` under `strict`.

**2.2 Conditional loading.**

```tsx
useEffect(() => {
  if (enabled && !frames && typeof window !== 'undefined') {
    import('./animation-frames.js').then(m => setFrames(m.frames)).catch(() => setEnabled(false))
  }
}, [enabled, frames, setEnabled])
```

**2.3 Defer third-party / 2.4 heavy components.**

```tsx
import dynamic from 'next/dynamic'
const Analytics = dynamic(() => import('@vercel/analytics/react').then(m => m.Analytics), { ssr: false })
const MonacoEditor = dynamic(() => import('./monaco-editor').then(m => m.MonacoEditor), { ssr: false })
```

**2.5 Preload on intent.**

```tsx
const preload = () => { if (typeof window !== 'undefined') void import('./monaco-editor') }
<button onMouseEnter={preload} onFocus={preload} onClick={onClick}>Open Editor</button>
// or in an effect when a feature flag turns on: void import(...).then(m => m.init())
```

## 3. Server-Side

**3.1 Authenticate Server Actions.** Validate → authenticate → authorize → mutate,
all inside the action.

```ts
'use server'
export async function updateProfile(data: unknown) {
  const validated = updateProfileSchema.parse(data)      // zod
  const session = await verifySession()
  if (!session) throw new Error('Unauthorized')
  if (session.user.id !== validated.userId) throw new Error('Can only update own profile')
  await db.user.update({ where: { id: validated.userId }, data: { name: validated.name, email: validated.email } })
}
```

**3.2 Duplicate RSC serialization.** Send once, transform on the client.

```tsx
<ClientList usernames={usernames} />            // not also usernamesOrdered={usernames.toSorted()}
// client: const sorted = useMemo(() => [...usernames].sort(), [usernames])
```

**3.3 Cross-request LRU.**

```ts
import { LRUCache } from 'lru-cache'
const cache = new LRUCache<string, any>({ max: 1000, ttl: 5 * 60 * 1000 })
export async function getUser(id: string) {
  const cached = cache.get(id); if (cached) return cached
  const user = await db.user.findUnique({ where: { id } }); cache.set(id, user); return user
}
```

**3.4 Hoist static I/O.** Module-level promise, awaited per request (full
font/logo OG-image example in `rules/server-hoist-static-io.md`; sync
alternative is `readFileSync(join(process.cwd(), 'public/fonts/Inter.ttf'))`).

```ts
const fontData = fetch(new URL('./fonts/Inter.ttf', import.meta.url)).then(r => r.arrayBuffer())
export async function GET() { const font = await fontData; /* ... */ }
```

**3.5 Minimize RSC props.** `<Profile name={user.name} />`, not the 50-field
`user` object when the client reads one field.

**3.6 Parallel fetching by composition.** Sibling async components, or a
`children` slot, instead of a parent awaiting before rendering the child.

```tsx
export default function Page() { return <div><Header /><Sidebar /></div> }
async function Header() { const data = await fetchHeader(); return <div>{data}</div> }
async function Sidebar() { const items = await fetchSidebarItems(); return <nav>{items.map(renderItem)}</nav> }
```

**3.7 Parallel nested fetching.** Chain inside each item.

```ts
const chatAuthors = await Promise.all(chatIds.map(id => getChat(id).then(chat => getUser(chat.author))))
```

**3.8 React.cache().** Primitive or same-reference arguments only.

```ts
import { cache } from 'react'
export const getCurrentUser = cache(async () => {
  const session = await auth()
  if (!session?.user?.id) return null
  return db.user.findUnique({ where: { id: session.user.id } })
})
// getUser({ uid: 1 }) twice = two misses (new object); reuse one params object or pass uid.
```

**3.9 after().**

```tsx
import { after } from 'next/server'
import { headers } from 'next/headers'
export async function POST(request: Request) {
  await updateDatabase(request)
  after(async () => { logUserAction({ userAgent: (await headers()).get('user-agent') ?? 'unknown' }) })
  return Response.json({ status: 'success' })
}
```
