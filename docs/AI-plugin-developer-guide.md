# ChatRoom Plugin System — AI Spec

> Target: AI code generation for `.ctpark` / `.mlpack` plugins.
> Loader: v=20261116c+. Doc rev: v1.8 (2026-11-16). All field/API names are case-sensitive.


---

## 1. Manifest (`.ctpark` = single JSON; `.mlpack` = ZIP of `manifest.json` + `main.js` + `style.css` + `assets/` + `companion/` (optional, companion-service only — `.ctpark` cannot carry service files))

```ts
interface Manifest {
  id: string;                      // required, lowercase+kebab, globally unique
  name: string;                    // required
  version: string;                 // required, SemVer
  description?: string;
  author?: string;
  category?: "theme";              // "theme" = theme plugin
  themeMode?: "light" | "dark";    // theme plugin only: lock color mode
  type?: "plugin" | "miniprogram"; // default "plugin"
  permissions?: Permission[];      // see §2
  ui?: UIEntry;                    // see §3; ignored for theme plugins
  css?: string; js?: string;       // inline; take priority over *File
  cssFile?: string; jsFile?: string;
  html?: string;                   // modal-mode body
  hooks?: { onLoad?: string; onUnload?: string }; // window fn names
  protocol?: { v: 1; sig: string }; // HMAC-SHA256 hex, see §7
  replaceImages?: Record<string, string>; // theme: CSS selector -> assets/ file or URL
  tabBar?: TabBarConfig; pages?: { content: string; path?: string }[]; // miniprogram only
  entry?: string;                  // .mlpack only: name of entry fn defined in main.js
  companion?: {                    // .mlpack only: companion service bundled under companion/ (admin-reviewed before release)
    main: string;                  // entry script relative to companion/, e.g. "server.js"
    basePath: string;              // same-origin proxy mount, e.g. "/apps/my-plugin/"
    entry?: string; health?: string; port?: number; startHint?: string; description?: string;
  };
}
```

## 2. Permissions → APIs (undeclared = `undefined` on `ctx`; self-check via `ctx.permissions: string[]`)

| permission    | ctx API                                                          |
|---------------|------------------------------------------------------------------|
| `storage`     | `storage: { get, set, remove, keys, clear }`                     |
| `network`     | `fetch(url, options?)` → `Promise<Response>`                     |
| `notify`      | `notify(title, options?)` → `Promise<boolean>`                   |
| `clipboard`   | `clipboard: { write(text), read() }`                             |
| `audio`       | `playSound(source: string \| SoundConfig)`                       |
| `theme`       | `getTheme()` + `onThemeChange(cb)`                              |
| `interplugin` | `sendToPlugin(id, msg)` + `onPluginMessage(cb)` + `getPlugin(id)` + `listPlugins()` |
| `timers`      | `setTimeout(fn, delay)` + `setInterval(fn, delay)` + `clearTimer(id)` |
| `dom`         | `getMountContainer(mount): HTMLElement`                          |
| `ai`          | `ai: { chat, chatJson, stream, image, search, room, forum, memory, user, quota, capabilities, call }` — server-side, quota-limited, see §5.5 |

## 3. UI Entry (one static entry per manifest; use `ctx.addEntry()` for more)

```ts
interface UIEntry {
  entry: "button";
  mount?: "toolbar" | "sidebar" | "floating" | "panel" | "input-toolbar" | "context-menu" | "modal";
  label?: string; icon?: string;        // Font Awesome class
  action?: string;                      // window fn name; signature (ctx, msgCtx?) => void
  category?: string; order?: number;    // order default 0
  mobileMode?: "miniprogram";           // multi-end: phone auto-opens as miniprogram
}
interface MessageContext { element: HTMLElement; messageId: string; message: { content?: string; text?: string } }
```

**Forum (论坛) mirror behavior** — chat & forum are two layers of the same page; `#app` hides when forum opens. The loader auto-mirrors entries, no plugin adaptation needed:

| mount             | in forum |
|-------------------|----------|
| `toolbar`         | auto-mirrored icon button in forum top bar (`#forumPluginToolbar`) |
| `sidebar`         | auto-mirrored icon+text item (`#forumPluginSidebar`, before admin group) |
| `floating`        | directly visible (body layer, above forum) |
| `panel` / `modal` | directly visible |
| `input-toolbar` / `context-menu` | hidden (no forum carrier) |

Note: mirroring clones appearance + click only; it does NOT relocate `getMountContainer('toolbar'|'sidebar')`. Custom DOM appended via `dom` permission into those containers is invisible in forum — use `ctx.addEntry` / `ctx.registerFloatingButton` for forum-visible interactions. `floating` works in every view.

## 4. Unprivileged APIs

```ts
ctx.pluginId: string
ctx.permissions: string[]
ctx.showToast(msg: string, type?: "info"|"success"|"error"|"warning"): void
ctx.openModal(dom: HTMLElement): void; ctx.closeModal(): void
ctx.openFloatingCard(cfg: FloatingCardConfig): string   // returns cardId
ctx.closeFloatingCard(cardId: string): boolean
ctx.openCompanionView(cfg?: CompanionViewConfig): string  // companion-service iframe view w/ health check
ctx.sendMessage(msg: string): void
ctx.getCurrentUser(): { username: string; avatar?: string }
ctx.on(ev: string, cb: Function): void; ctx.emit(ev: string, data?: any): void
ctx.addEntry(cfg: EntryConfig): string; ctx.removeEntry(id: string): boolean
ctx.updateEntry(id: string, patch: Partial<EntryConfig>): boolean
ctx.getEntries(filter?: { mount?: string; ownerPlugin?: string; source?: string }): EntryConfig[]
ctx.registerFloatingButton(cfg): string; ctx.registerInputButton(cfg): string
ctx.registerContextMenuItem(cfg): string; ctx.registerPanelItem(cfg): string
ctx.openCommandPalette(): void; ctx.openPluginCenter(): void
ctx.setFloatingPosition(id: string, x: number, y: number): boolean
ctx.getFloatingPosition(id: string): { x: number; y: number } | null
ctx.resetFloatingPosition(id: string): void
ctx.isMobile: boolean
ctx.ensureTouchSupport(el: HTMLElement): void
ctx.attachTouchClick(el: HTMLElement, handler: Function, options?): () => void
// forum-aware (no permission needed)
ctx.isForumMode(): boolean
ctx.getForumState(): { view: "home"|"board"|"thread"; boardId?: string; threadId?: string } | null
ctx.getCurrentRoomType(): "chat" | "forum"
ctx.getCurrentRoomId(): string | null   // chat -> room id; forum -> "forum"
// events (via ctx.on): "roomChange" {room, type:"chat"|"forum"} | "forumPageChange" {view,boardId,threadId} | "forumThreadOpen" {threadId,page}
```

```ts
interface FloatingCardConfig {
  id?: string; title?: string; width?: number; height?: number; x?: number; y?: number;
  content?: string | HTMLElement | ((body: HTMLElement) => void);
  closable?: boolean; resizable?: boolean; onClose?: () => void;
}
interface CompanionViewConfig {
  id?: string; title?: string; name?: string;
  basePath?: string;   // same-origin proxy mount, default manifest companion.basePath
  entry?: string;      // default manifest companion.entry
  health?: string;     // probe path relative to basePath; default companion.health ?? entry
  query?: string;      // e.g. "?theme=dark"
  width?: number; height?: number;          // default manifest window {width,height} ?? 960x640
  startHint?: string;                       // shown on the "service not running" error page
  closable?: boolean; resizable?: boolean; onClose?: () => void;
}
interface EntryConfig {
  id?: string; ownerPlugin?: string; mount: string; label: string; icon?: string;
  action: ((ctx: any, msgCtx?: MessageContext) => void) | string;
  category?: string; order?: number; source?: "static" | "dynamic";
}
```

## 5. Privileged API signatures

```ts
// storage (namespaced under localStorage key prefix plugin:{pluginId}:storage:)
ctx.storage.get(k: string): any | null; ctx.storage.set(k: string, v: any): void
ctx.storage.remove(k: string): void; ctx.storage.keys(): string[]; ctx.storage.clear(): void

// network: default timeout 15000ms; options accepts standard fetch options + options.timeout
ctx.fetch(url: string, options?): Promise<Response>

// notify: returns false if permission not granted
ctx.notify(title: string, options?: { body?: string; icon?: string; tag?: string; onclick?: () => void }): Promise<boolean>

// audio
ctx.playSound(src: string | { freq?: number; duration?: number; type?: "sine"|"square"|"sawtooth"|"triangle"; volume?: number }): void

// theme
ctx.getTheme(): "light" | "dark"
ctx.onThemeChange(cb: (t: "light"|"dark") => void): void   // auto-removed on unload

// interplugin
ctx.sendToPlugin(targetId: string, msg: any): boolean
ctx.onPluginMessage(cb: (fromId: string, msg: any) => void): void
ctx.getPlugin(id: string): { id: string; name: string; version: string; description?: string } | null
ctx.listPlugins(): { id: string; name: string; version: string; description?: string }[]
```

## 5.5 AI / Agent API (`ctx.ai`, permission `ai`)

Model calls are executed **by the chat server on your behalf, but the model configuration belongs to your plugin**. No third-party API key is stored on the server: pass `provider: { apiKey, baseUrl, model }` with each call — the server only forwards it for that one request and never persists or logs it. Keep the key in your own plugin storage (`ctx.storage`) or in your companion service. Every call is still gated by an admin-configured per-plugin action allowlist and a daily call limit (anti-abuse; only `chat` / `stream` / `image` / `search` count).

```ts
interface ModelProvider { apiKey: string; baseUrl: string; model?: string }  // baseUrl must be http(s)
```

```ts
// brain
ctx.ai.chat(opts: { provider: ModelProvider; system?: string; prompt?: string; messages?: {role:"system"|"user"|"assistant"; content:string}[]; images?: string[]; temperature?: number; maxTokens?: number }): Promise<{ text: string; quota: Quota }>
ctx.ai.chatJson(opts): Promise<{ text: string; json: any | null; quota: Quota }>
ctx.ai.stream(opts & { onChunk(delta: string): void }): Promise<{ text: string }>
ctx.ai.image({ provider: ModelProvider; prompt: string; images: string[] }): Promise<{ text: string }>
ctx.ai.search(query: string | { query: string }): Promise<{ query: string; text: string }>   // no provider needed: server-side search (admin may disable; see capabilities().searchEnabled)
ctx.ai.quota(): Promise<{ day: string; used: number; limit: number; remaining: number }>
ctx.ai.capabilities(): Promise<{ actions: string[]; quota: Quota; model: string; providerRequired: boolean; searchEnabled: boolean }>
ctx.ai.call(action: string, payload?: object): Promise<any>   // low-level escape hatch

// room (context + speak as "pluginName · Agent", never impersonating a human)
ctx.ai.room.list(): Promise<{ rooms: { id; name; type; humanCount }[] }>
ctx.ai.room.info(roomId?: string): Promise<{ room: { id; name; description; userCount } }>
ctx.ai.room.history(opts?: number | { roomId?: string; limit?: number }): Promise<{ messages: { nickname; content; type; isAI; timestamp }[] }>
ctx.ai.room.online(roomId?: string): Promise<{ users: { id; nickname; avatar }[] }>
ctx.ai.room.send(text: string, opts?: { roomId?: string }): Promise<{ messageId }>

// forum (author = plugin Agent; `announce` board is forbidden)
ctx.ai.forum.boards(): Promise<{ boards: { id; name; description }[] }>
ctx.ai.forum.threads(opts?: { boardId?; keyword?; page?; pageSize? }): Promise<{ total; page; pageSize; threads }>
ctx.ai.forum.thread(threadId: number): Promise<{ thread }>
ctx.ai.forum.search(keyword: string): Promise<{ results }>
ctx.ai.forum.createThread({ boardId: string; title: string; content: string; tags?: string[] }): Promise<{ threadId; thread }>
ctx.ai.forum.createPost({ threadId: number; content: string }): Promise<{ postId; floor }>

// memory (server-persisted, per plugin; single key <= 8KB, total <= 64KB)
ctx.ai.memory.set(key: string, value: any): Promise<{ key; saved: true }>
ctx.ai.memory.get(key?: string): Promise<{ value?: any; entries?: Record<string, any> }>
ctx.ai.memory.remove(key: string): Promise<{ key; deleted: true }>
ctx.ai.memory.keys(): Promise<{ keys: string[] }>

// current user
ctx.ai.user.me(): Promise<{ user: { id; nickname; username; avatar; title } }>
```

All methods reject with `Error & { code }`: `no_provider` | `bad_request` | `disabled` | `plugin_disabled` | `forbidden` | `quota_exceeded` | `busy` | `untrusted` | `upstream` | `empty` | `timeout` | `no_socket`.

Minimal agent example (key read from the plugin's own storage):

```js
window.agent = async function (ctx) {
  if (!ctx.ai) return ctx.showToast('need "ai" permission', 'info');
  const provider = ctx.storage.get('provider');            // { apiKey, baseUrl, model }
  if (!provider || !provider.apiKey) return ctx.showToast('configure model key first', 'info');
  const { messages } = await ctx.ai.room.history({ limit: 30 });
  const digest = messages.map(m => `${m.nickname}: ${m.content}`).join('\n');
  const r = await ctx.ai.chat({ provider, system: '聊天室助手，回答简洁。', prompt: `总结这段讨论：\n${digest}` });
  await ctx.ai.room.send(r.text);
  await ctx.ai.memory.set('last_summary_at', Date.now());
};
```

Rules: never call AI in a tight loop or inside message/render callbacks; debounce or use `ctx.setInterval` with >= 30s. Do not fabricate history — always read it via `room.history`. Keep model keys in `ctx.storage` or your companion service — never hard-code them into the plugin bundle or send them anywhere else.

## 6. Miniprogram mode

| type           | mobileMode     | desktop            | mobile              |
|----------------|----------------|--------------------|---------------------|
| `"plugin"`     | `"miniprogram"`| run action         | full-screen miniprogram |
| `"miniprogram"`| —              | full-screen (suggest mobile) | full-screen |

```ts
ctx.setNavigationBarTitle(title: string): void
ctx.showNavigationBarBackButton(show: boolean): void
ctx.switchTab(index: number): void     // tabBar page index (0-based)
ctx.navigateTo(url: string): void      // reserved
ctx.navigateBack(delta?: number): void // reserved
ctx.closeMiniprogram(): void
```
`tabBar.list` requires >= 2 items; `pages` order maps 1:1 to `tabBar.list`.

## 6.5 Companion service (伴侣服务)

For plugins backed by a local companion process (e.g. Node server). The companion UI MUST be loaded through a same-origin reverse proxy on the web server (Apache `ProxyPass`), never via `http://host:port` — that avoids CSP `frame-src` blocks, mixed content, and LAN cross-port issues.

Manifest fields (all optional but recommended):

```json
"window": { "width": 1080, "height": 700 },
"companion": {
  "main": "server.js",
  "port": 8099,
  "basePath": "/apps/myapp/",
  "entry": "index.html",
  "health": "index.html",
  "startHint": "cd /d plugins\\companions\\myapp && node server.js"
}
```

- `main` / `port`: entry script and listen port, recorded in the deployment manifest (port must be unique across plugins).
- `basePath`: same-origin proxy mount (must end with `/`). Also proxy any absolute API prefixes the companion page uses (e.g. `/bili/`).
- `health`: probe path; loader GETs `basePath + health` (4s timeout, `resp.ok` = up). Default = `entry`.
- Loader flow: open card → loading → probe → iframe `basePath + entry + query`; on failure render "伴侣服务未启动" page with `startHint` + retry button.
- Desktop renders a floating card; in miniprogram mode (mobile) the same call is intercepted into the full-screen page — one code path for both.
- `ui.mobileMode: "miniprogram"` gates on `ctx.isMobile` only: desktop runs `ui.action` normally.

Minimal main.js:

```js
function myAppInit(ctx) {
  window.myAppOpen = function(c) {
    c.openCompanionView({ id: "myapp-card", title: "My App", query: "?theme=" + (c.getTheme ? c.getTheme() : "dark") });
  };
}
window.myAppInit = myAppInit;
```

### 6.5.1 Packaging & deployment isolation

Companion services ship **only** as `.mlpack` — put every server file under `companion/` in the ZIP (`.ctpark` cannot carry them, and room-level plugin upload rejects them).

```
myapp.mlpack
├── manifest.json
├── main.js
├── companion/server.js
├── companion/package.json
└── companion/public/index.html
```

On install/enable the loader extracts `companion/**` as base64 and POSTs it to `POST /api/plugins/companion` with the login session token (`X-Session-Token`).

```
plugins/companions/<pluginId>/     # one isolated directory per plugin
├── server.js
├── .htaccess                      # Require all denied
└── companion-meta.json            # ownerId / deployedBy / port / files / deployedAt
```

Backend rules (all enforced server-side; do not rely on the client):

| Rule | Behavior |
|---|---|
| Auth | No/invalid session token → 401 |
| Ownership | First deployer becomes `ownerId`; others get 403 on overwrite |
| Admin override | Admin may overwrite any plugin, but **only content changes** — `ownerId` stays with the original deployer, `deployedBy` records the last real deployer |
| Cleanup | `DELETE /api/plugins/companion?pluginId=` removes the dir; owner or admin only |
| HTTP access | `.htaccess` (`Require all denied`) + `RewriteRule ^companions` → 403, sources never downloadable |
| Port | Duplicate `companion.port` → 409 naming the occupying plugin |
| Limits | ≤ 8MB per file, ≤ 48MB total, ≤ 400 files; `..`/absolute paths rejected |
| Process | Backend only writes files and registers metadata; **it never spawns the service** — users start it per `startHint` |

Path safety is double-checked (`pluginId` regex + `startsWith` on the companion root and temp dir), and writes go to a temp dir that atomically replaces the old one, so a failed deploy never leaves a half-written plugin.

## 7. Trusted-plugin protocol

```
payload = id + "|" + name + "|" + version
sig     = HMAC-SHA256(payload, "lxh-plugin-protocol-2026")   // 64-char hex
```
Add `{ "protocol": { "v": 1, "sig": "<hex>" } }` at manifest root. Trusted plugins: `ctx.isTrusted === true`; skip JS syntax check (supports module/importmap); auto-granted all permissions.

## 8. Theme plugin rules

- Set `category: "theme"`; do not set `ui`/`js`/`action`. Installed disabled by default; only one active at a time.
- Override CSS vars under `:root, [data-theme="light"], [data-theme="dark"]`.
- These 8 vars must use `!important` (override inline styles): `--primary`, `--primary-hover`, `--primary-active`, `--primary-light`, `--primary-dark`, `--primary-rgb`, `--primary-color`, `--color-primary-rgb`.
- Override hard-coded backgrounds with `!important`; global decorations on `body` should set `pointer-events: none`.
- **Forum bridge**: `forum.css` maps `--forum-*` tokens to global tokens via `.forum-app, :root` double selector, so a theme plugin automatically overrides the forum too — no forum-specific selectors needed. Theme mode (light/dark) also propagates to forum.

## 9. Lifecycle & cleanup

`applyPlugin` → inject CSS/JS → mount UI → register entries/hooks. `disable` removes DOM/entries and clears managed resources (preserves data). `remove` additionally deletes pluginData and localStorage.

Auto-cleaned (no manual work): `ctx.setTimeout/setInterval`, `ctx.onThemeChange`, `ctx.onPluginMessage`, dynamic/static entry DOM, injected CSS/JS tags.
Manual cleanup needed: `ctx.on()` listeners, DOM inserted via `getMountContainer`, native `setTimeout/setInterval`, globals attached to `window`/`document` — handle in `hooks.onUnload`.

Forum events (`forumPageChange` / `forumThreadOpen` / `roomChange`) are delivered on the same `ctx.on` bus; listeners registered via `ctx.on` must be unbound in `hooks.onUnload` like any other manual listener. Forum mirror DOM (`#forumPluginToolbar` / `#forumPluginSidebar`) is auto-removed on disable — no manual cleanup.

## 10. Code-generation rules for AI

1. Mount action fns on `window`: `window.<pluginId>Action = function(ctx, msgCtx) { ... }`.
2. Prefix function names and CSS classes with the plugin `id` to avoid collisions.
3. `try/catch` all async work; report errors via `ctx.showToast(err.message, "error")`.
4. Use `ctx.setInterval` (not native `setInterval`) for any timer that should stop on unload.
5. Declare only permissions actually used.
6. For `context-menu` entries, guard `if (!msgCtx) return;` inside the action.
7. Theme plugin = `css` + `category: "theme"` only; no `ui`/`js`/`action`.
8. `.mlpack`: define the fn named by `manifest.entry` in `main.js` with signature `(ctx) => void`.
9. Do not prefix `storage` keys (loader adds namespace automatically).
10. AI features require `permissions: ["ai"]`; use `ctx.ai.*` (never `fetch` an LLM directly). Keep model keys in `ctx.storage` (needs `storage` permission) or your companion service, and pass them as `provider` on each call — never hard-code keys into the plugin bundle. Guard `if (!ctx.ai) return;`, wrap calls in `try/catch` and branch on `err.code === "no_provider" / "quota_exceeded"`. Do not call AI inside render/message callbacks or tight loops.

## 11. Embedding the chatroom inside a plugin site

The chatroom main page sends `X-Frame-Options: SAMEORIGIN` and cannot be framed by third-party plugin sites. Use the dedicated embed entry instead — never embed the homepage directly.

- Embed URL: `https://<host>/xiaoheiwo/chat/embed/`
- Only `/xiaoheiwo/chat/embed/` drops `X-Frame-Options` and sets `Content-Security-Policy: frame-ancestors *`; every other path (including `/xiaoheiwo/chat/`) stays unframeable.
- The embed page is the full SPA (resources resolved back to the main directory via `<base href="/xiaoheiwo/chat/">`).

```html
<iframe src="https://<host>/xiaoheiwo/chat/embed/"
        allow="clipboard-write; autoplay; fullscreen"
        style="width:100%;height:600px;border:0"></iframe>
```

Config discovery (public, read-only, no auth token, no user data):

```
GET /api/client/embed/config → { success, embedUrl, frameAncestors, usage, notes }
```

```javascript
const cfg = await fetch('/api/client/embed/config').then(r => r.json());
frame.src = new URL(cfg.embedUrl, location.origin).href;
```

Rules: do not point iframes at non-embed paths; do not try to bypass the header with query params; the config endpoint exposes no credentials; login state relies on cookies (third-party cookie blocking requires in-frame login). The allow-list of embedding origins is intentionally not maintained by the platform — `frame-ancestors *` permits any origin to frame this one dedicated path only.

