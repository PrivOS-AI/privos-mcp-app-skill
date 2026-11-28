# UI

The UI is a React app under `src/ui/` built on `@privos_ai/app-react`. It runs in a sandboxed
frame inside the workspace, and every call it makes goes through the host.

## Shape

```tsx
import { PrivosAppProvider, usePrivosCapability, usePrivosContext } from '@privos_ai/app-react';

function Dashboard() {
  const ctx = usePrivosContext();
  const lists = usePrivosCapability('lists:read');
  // read optional data only when lists.granted; show a degraded state otherwise
}

export default function App() {
  return <PrivosAppProvider><Dashboard /></PrivosAppProvider>;
}
```

- `usePrivosCapability(scope)` returns `{ resolved, granted, scope }`. It is a presentation
  helper: wait for `resolved`, read optional data only when `granted`, and show the
  `degradedBehavior` you declared otherwise. The Hub still authorizes every call.
- `usePrivosContext()` returns display context (`userId`, `username`, `roomId`, `roomName`,
  `theme`, `userRoles`, ...). It carries no token.
- A UI that calls your own server tools does so through the host bridge
  (`usePrivosApp().callServerTool`), never by sending a user id as proof of who is calling.

## Fast by default

Platform guide: [Building fast apps](https://github.com/PrivOS-AI/privos-dev-docs/blob/main/mcp-app-platform/building-fast-apps.md).

**Read List data in the browser.** `app.rest()` and the Hub's own `mcpapp.*` / `privos.*` tools
are answered by the Hub. A tool of the app's own goes to the app server, which must then call the
Hub again for every read, one after another; through a managed runtime that costs seconds. So:

- the UI reads `lists.listByRoomId` (`lists:read`) and `items.query` (`lists:query`) with
  `app.rest()`, a window of 20 to 50 items with only the `fields` it renders, paged by
  `nextCursor`;
- simple writes go the same way (`items.create`, `items.update`, `lists:write`);
- a server tool is for what the browser cannot do: a secret or third-party call, a write that
  enforces a rule across records or must be idempotent, data the user may not read, background
  work, and tools agents call.

The Hub gives the browser exactly what the user may see. A field that must stay hidden from users
who can open the List belongs in another list, not behind a server tool that reshapes it.

**Draw first, check in the background.** The first render shows the layout with the saved copy or
a placeholder. Never gate the screen on the context push, an access check, a setup or status tool
or a licence check, and never unmount a drawn screen while one refreshes. When a check fails or the
user must decide, open one modal `<dialog>` with `showModal()` and the action that resolves it
(Retry, Confirm, how to get access), and show the degraded state inline too.

**Offline first.** Show the last copy from `app.storage` at once with its age, refresh in the
background (on open, on `visibilitychange`, after writes; no tight polling loops), and replace it.
Sync changes with `items.query` and `filter.updatedAt.gte`, and deletions with `items.deleted` (also
`lists:query`); re-read the whole list when it answers `fullResyncRequired` or an older Hub refuses it.
Key copies as `v1:{userId}:{roomId}:{name}`: the storage belongs to the browser profile and
survives a logout. Store only what the screen shows, a few hundred KB at most, never tokens,
salaries or other personal data, and drop the copy when access is revoked. Writes are optimistic:
show the change, send it, put the old value back and open the dialog on a refusal. A failed storage
write is ignored.

The scaffold's (create-privos-mcp-app 0.7.0 and later) `src/ui/offline-cache.ts` (`useCachedRead`, `cacheKey`) and
`src/ui/notice-dialog.tsx` implement this; when an app was scaffolded without them, copy the
pattern from the guide.

## Hooks and the scopes they need

Every host tool a UI calls needs its scope declared in `privos-app.json`, or the call is
refused. The Hub maps a `privos.X` tool name to its `mcpapp.X` tool. The full mapping is in
`host-tools.json`; the scope values are in [permission-catalog.md](permission-catalog.md).

| UI call | Host tool | Scope |
|---|---|---|
| `usePrivosContext()` | `mcpapp.context.get` | none |
| `useLists(roomId)` | `privos.lists.getAll` | `lists:read` |
| `useRoom(roomId)` | `privos.rooms.get` | `rooms:read` |
| `useFiles(roomId)` | `privos.files.getAll`, which **does not exist** on the Hub | do not use it |
| `usePrivosTool('privos.files.getByChannel', { channelId })` | `mcpapp.files.getByChannel` | `files:read` |
| `usePrivosTool('privos.lists.getItems', ...)`, other list reads | `mcpapp.lists.*` reads | `lists:read` |
| list writes (`createItem`, `updateItem`, ...) | `mcpapp.lists.*` writes | `lists:write` |
| filtered item queries | `mcpapp.lists.queryItems` | `lists:query` |
| `mcpapp.db.*` reads / writes | app database | `db:read` / `db:write` |
| `mcpapp.db` schema calls | app database schema | `db:schema:read` / `db:schema:write` |
| `mcpapp.messages.getRecent` / `send` | messages | `messages:read` / `messages:send` |
| `mcpapp.users.get`, `getCurrent`, `getByIds` | users | `users:read` |
| `mcpapp.notifications.create` | notifications | `notifications:write` |
| `app.uploadFile(...)` | file upload | `files:write` |
| `app.rest({ path })` | a hub REST path | the scope that covers the path, else HTTP 403 |
| `app.storage.get/set/remove` | host `localStorage`, per app | none |

`useFiles` in `@privos_ai/app-react` 0.8.0 calls a tool the Hub does not have, so it always
fails. Use `usePrivosTool('privos.files.getByChannel', { channelId: roomId })` and declare
`files:read`. `app.rest({ method: 'GET', path: 'file-management.files.channel/' + roomId })` is
the REST equivalent.

`usePrivosTool(name, args)` auto-fetches and skips the fetch while any argument is empty.
Use it for reads. Do mutations in event handlers with `usePrivosApp().callServerTool(...)`.

## The frame

The app document runs in an opaque origin:

- Its own `localStorage` and IndexedDB throw or are wiped. Use `app.storage` for device-local
  preferences and offline-first copies, and the server (or `mcpapp.db`) for anything that must
  follow the user.
- `window.alert`, `confirm` and `prompt` do nothing: the sandbox does not allow modals. Use an
  in-page `<dialog>`.
- The microphone and wake lock go through the host (`app.startMicrophone`,
  `app.requestWakeLock`), and the tool must declare `microphone` or `screen-wake-lock` in its
  `ui.permissions`. Camera is not brokered.
- Files a server returns as bytes arrive as a base64 envelope through `app.rest`; pass
  `responseType: 'blob'` to have the host decode it.
- A tool's `ui.csp` widens the frame's content security policy for the origins you list;
  `ui.hideAiChat: true` on the room-tab tool hides the hub's AI chat launcher.

## Nothing secret belongs in UI code

The built UI is served to every user who opens the app, and the dev UI to anyone who can
reach the dev server. So:

- No API keys, tokens, passwords or private URLs in `src/ui/`, in a `VITE_*` variable or in
  the manifest. `VITE_*` values are compiled into the bundle.
- No user token: the hook does not expose one, and the raw host tool `mcpapp.context.get`
  returns one only to direct callers. Do not build on it.
- Anything that needs a secret is a server tool. The UI asks, the server acts with its
  own environment.
- A static shell must not contain per-user data (template placeholders or JWT-shaped tokens);
  `npm run manifest:lint:publish` flags that.

## Dev loop

`npm run dev` serves the UI live from a Vite server on port 5173; the workspace page loads
its scripts from that origin, and edits appear without a rebuild or a reload. The browser that
shows the workspace must run on the machine that runs Vite, or reach it through a forwarded
port. For a forwarded or tunnelled address set `PRIVOS_DEV_UI_ORIGIN` to an http(s) origin
without a path, for example `PRIVOS_DEV_UI_ORIGIN=https://dev.example.com npm run dev`. For an INSTANT
app's workspace preview see [app-kinds.md](app-kinds.md#instant-details).

## Build

`npm run build` writes the UI to `dist/` and (server apps) the server to `dist-server/`.
`serveBuiltUi` validates the whole build at boot: hashed assets and no source maps, so a broken
build stops the process instead of showing a blank frame. The signed bundle has budgets of
2 MB per file, 256 files and 64 MB in total. `ui.distDir` in the manifest names the output
directory when it is not `dist`.

## Theme

`PrivosAppProvider` writes the workspace's `--base-*` CSS variables onto the document. Use
them with fallbacks so the app still looks right before the first context arrives:

```css
body { background: var(--base-bg-main, #fff); color: var(--base-text-primary, #111); }
```

## Tests

Test UI states that depend on a scope: granted, not granted, unresolved. Test the cache helpers
against a fake `app.storage`, including one that throws. Keep the scaffold's
manifest tests; they fail when a `ui://` URI points at another app id.

Sources: [React SDK reference](https://github.com/PrivOS-AI/privos-dev-docs/blob/main/mcp-app-platform/react-sdk-reference.md),
[theme inheritance](https://github.com/PrivOS-AI/privos-dev-docs/blob/main/mcp-app-platform/theme-inheritance.md),
[the signed UI bundle](https://github.com/PrivOS-AI/privos-dev-docs/blob/main/mcp-app-platform/ui-bundle.md)
and the `@privos_ai/app-react` 0.8.0 package.
