# Frontend Application Shell (Infrastructure)

## 1. Module overview

The Next.js scaffolding shared by every business screen: route groups and their layouts, session/query/theme providers, the permission-driven sidebar, and the AG Grid + Ant Design presentation conventions (`grid-props` builders, shared modal components) that every feature module reuses rather than reimplementing.

**Where it lives:**

| Concern | Path |
|---|---|
| Route-level access gate | `CAG.Admin.UI/src/middleware.ts` |
| Root/route-group layouts | `src/app/(pages)/layout.tsx`, `(details)/layout.tsx`, `(auth-pages)/layout.tsx` |
| App-wide providers | `src/app/providers/app-providers.tsx`, `react-query-client.tsx`, `toast-provider.tsx` |
| Navigation | `src/app/components/sidebar/`, `src/app/constants/navbar-items-config.ts` |
| Grid framework | `src/app/constants/grid-props/*.ts` (22 files), `src/app/components/grid/*.tsx` (24 renderers) |
| Shared modals | `src/app/components/modals/*.tsx` |
| Theming | `src/app/constants/antd-theme-config.ts`, `src/app/styles/` |

## 2. Business perspective

### 2.1 Business purpose

Every business module ([Rider Management](rider-management.md), [Payroll Management](payroll-management.md), etc.) needs a consistent way to be reached only by permitted staff, rendered inside the same navigation chrome, and presented through the same data-grid and modal conventions — so the portal reads as one product rather than 18 disconnected tools. This module is that connective tissue.

### 2.2 Key use cases

1. **A staff member navigates the app** — the sidebar shows only the modules their role has any permission on; route entry is independently re-checked by middleware regardless of whether a sidebar link was clicked or a URL was typed directly.
2. **A staff member's session expires mid-use** — middleware detects `expiresAt` has passed and force-redirects to sign-in, clearing NextAuth cookies.
3. **A developer adds a new list screen** — reuses `buildXColumnDefs()` + AG Grid + the shared modal shell rather than building a bespoke table.

### 2.3 Business rules & logic

- **Permission enforcement exists at three independent layers with three different matching rules**, all keyed off the same `session.user.modulepermissions` string array but implemented differently:
  1. `middleware.ts` — resolves the request path to a single expected module code via `RolePageCode`, then checks `permission.includes(roleCode)` for an **exact-enough substring match** against the full `"MODULE.TYPE"` string.
  2. `sidebar.tsx` — filters nav items where `session.user.modulepermissions.some(p => p.includes(item.id))`, i.e., "does the role have *any* permission (view/edit/delete) on this module," using the same substring `.includes()` technique keyed by module code alone.
  3. `useHasPermission(module, permissionType)` (component level, see [Authentication & Authorization](authentication-authorization.md)) — builds the exact string `${module}.${permissionType}` and checks for an exact array match, not a substring.
  [Inferred] All three happen to agree today because no module code is a substring of another (verified against the 13 codes in `ModuleCodes`), but the substring-based checks in (1) and (2) are one poorly-chosen future module code away from a false match.
- **`/Payslip/[id]` is a hardcoded bypass** in `middleware.ts` — any authenticated session, regardless of module permissions, can reach a payslip detail page (explicit: `if (normalized.includes("/payslip/")) return NextResponse.next();`). [Inferred] Likely because a rider or a user without `CAG_FINANCE` access should still be able to open their own payslip link (e.g., from an email or the HR workflow), but the carve-out is path-based, not identity-based — it does not verify the payslip belongs to the requester.
- **A denied route redirects to the user's first permitted module, not a 403 page.** `middleware.ts` derives this by reverse-matching `session.modulepermissions[0]` back against `RolePageCode` entries (explicit).
- **Route table (`RolePageCode`) is maintained by hand and must be kept in sync with the App Router's actual folder structure** — a new page whose path isn't added to `RolePageCode` resolves to `roleCode === undefined`, which the middleware treats as "not authenticated" and redirects to sign-in even for a fully permitted user (explicit, `middleware.ts` line: `else if (!session?.modulepermissions?.length || !roleCode) isAuthenticated = false`).
- **React Query defaults suppress background refetch on focus and disable retries app-wide** (`refetchOnWindowFocus: false, retry: false` in `react-query-client.tsx`) — a deliberate, global choice that every hook in every module inherits unless it overrides.
- **Calendar dates use `DD/MM/YYYY` for display, with `DDMMYYYY` also accepted when typing into shared date pickers.** `AppDatePicker` and the shared date-range pickers emit `DD/MM/YYYY`; callers continue converting to the API's existing ISO date format where needed. Date-only values in UI lists and generated reports follow `DD/MM/YYYY`. Excel/template imports accept compact `DDMMYYYY` text alongside existing date formats.
- **The app offers persistent light, dark, and system themes.** The theme preference is available under Profile → Appearance and is stored in browser local storage. System mode follows the operating system's `prefers-color-scheme` setting, including live changes; users with no stored preference remain in light mode for backward compatibility. A bootstrap script applies the resolved theme before hydration across authenticated, detail, and sign-in layouts. Ant Design controls and AG Grid share the active theme.
- **Theme colors are semantic tokens.** `styles/global.css` defines the light and dark values for page/surface levels, content hierarchy, borders, status colors, charts, and skeletons. Tailwind exposes them as `bg-surface-*`, `text-content-*`, and `border-*` utilities; new UI should prefer those over literal neutral colors. A compatibility layer keeps existing neutral and status utilities readable in dark mode while they are incrementally migrated.
- **Shared and third-party surfaces follow the same tokens.** AG Grid text, headers, rows, and borders use CSS variables; chart labels, tooltips, and series palettes, loading skeletons, phone controls, and Toastify are theme-aware. Placeholder text uses the content-muted token for readable contrast. Ant Design uses the matching light/dark `ConfigProvider` themes. Print/PDF regions (including receipts and payslips) intentionally retain their light output.

### 2.4 End-to-end business flows

**Route access — see the full flowchart already documented in [Authentication & Authorization](authentication-authorization.md) §2.4; this module owns that logic (`middleware.ts` lives here), that module owns the identity/claims it operates on.**

**Sidebar construction on session load:**

```mermaid
flowchart TD
    A[Session loads with modulepermissions] --> B[sidebarConfig — static list of groups/items,<br/>each item.id = a ModuleCode]
    B --> C["For each item: does any permission string<br/>.includes(item.id)?"]
    C -- yes --> D[Item shown]
    C -- no --> E[Item hidden]
    D --> F[Active item/parent highlighted by matching usePathname against item.link]
```

### 2.5 Actors & interactions

| Actor | Role |
|---|---|
| Every authenticated user | Subject of route/sidebar filtering |
| Every business module's pages | Consume the shared layouts, providers, grid framework |
| `next-auth/jwt.getToken` | Read by `middleware.ts` on every matched request (Edge runtime) |

## 3. Technical perspective

### 3.1 Architecture overview

Next.js App Router with **route groups** (parenthesized folders that don't affect the URL) used to apply different layouts to different page categories: `(pages)` gets the sidebar/top-nav chrome and a server-side session check; `(details)` gets a lighter detail-page chrome; `(auth-pages)` gets neither. A single `middleware.ts` runs at the edge for every non-static, non-API request (`matcher: ["/((?!.*\\..*|_next|api).*)"]`) ahead of any layout or page code.

```mermaid
graph TD
    Req[Incoming request] --> MW["middleware.ts (Edge)"]
    MW -->|expired/no session| SignIn[/Auth/SignIn]
    MW -->|no permission for path| Redirect[Redirect to first permitted module]
    MW -->|ok| Routing[Next.js route resolution]
    Routing --> PagesGroup["(pages)/layout.tsx<br/>getServerSession + redirect if none"]
    Routing --> DetailsGroup["(details)/layout.tsx"]
    Routing --> AuthGroup["(auth-pages)/layout.tsx"]
    PagesGroup --> Providers[AppProviders]
    DetailsGroup --> Providers
    Providers --> SessionProvider[NextAuth SessionProvider]
    SessionProvider --> RQ[ReactQueryClient]
    RQ --> AntD[ConfigProvider — antdTheme]
    AntD --> Page[Page content]
    PagesGroup --> Sidebar[Sidebar — permission-filtered]
```

### 3.2 Component breakdown

| Component | Responsibility | Key logic | Dependencies |
|---|---|---|---|
| `middleware.ts` | Edge-level route gate | `resolveRoleCode` (regex-converts `[param]` segments), expiry check, redirect logic | `next-auth/jwt`, `RolePageCode`, `RolePageCode` enum from [Authentication & Authorization](authentication-authorization.md) |
| `(pages)/layout.tsx` | Server-rendered shell: session fetch, redirect-if-none, sidebar + top-nav + background image | `getServerSession(authOptions)` | NextAuth, `Sidebar`, `TopNav`, `AutoLogout` |
| `AppProviders` | Composes all client-side providers in one place | — | `SessionProvider`, `ReactQueryClient`, `ConfigProvider` (antd), `ToastProvider`, `Suspense`+`Loading` |
| `ReactQueryClient` | Single `QueryClient` instance, dev-only devtools | `refetchOnWindowFocus:false`, `retry:false`, custom `shouldDehydrateQuery` | TanStack Query |
| `Sidebar` | Permission-filtered, path-aware navigation | active-item detection by pathname matching, `useGetUserImage` for the avatar | `navbar-items-config.ts`, session |
| `grid-props/*.ts` (22 files) | Per-feature AG Grid `ColDef[]` builders (`buildXColumnDefs`) | cell renderers, `valueGetter`s for computed columns | `components/grid/*` renderers |
| `components/grid/*` (24 files) | Reusable cell renderers (status badges, action buttons, progress bars) | e.g. `RiderStatus`, `HelpdeskStatusBadge`, `PercentageBar` | AG Grid `ICellRendererParams` |
| `components/modals/*` | Shared modal shells (`add-edit-modal`, `alert-modal`, `filters-modal`) reused across feature-specific modals | — | Ant Design `Modal` |

### 3.3 Detailed technical flows

**Dynamic-route matching in `resolveRoleCode`** — the mechanism that lets `RolePageCode`'s static map cover parameterized routes like `/Rider/[riderId]`:

```mermaid
flowchart TD
    A["Incoming path, e.g. /Rider/RD260042"] --> B[normalizePath: strip trailing slash, lowercase]
    B --> C["For each RolePageCode entry, e.g. '/Rider/[riderId]'"]
    C --> D["Convert to regex: replace [param] segments with [^/]+,<br/>anchor with ^...$"]
    D --> E{Regex matches<br/>normalized path?}
    E -- yes --> F[Return that entry's module code]
    E -- no --> C
    E -- no more entries --> G[Return undefined -> treated as unauthenticated]
```

### 3.4 API & interface documentation

Not an HTTP API surface — this module's "interface" is the `RolePageCode` route table and the `SidebarItemType`/`SidebarGroupType` config shape in `constants/types.ts`, both of which every new page must be registered into by hand.

### 3.5 Database & data model

None directly — consumes `session.user.modulepermissions`, which originates from [Authentication & Authorization](authentication-authorization.md)'s `Role`/`RolePermission`/`PageModule` tables.

### 3.6 External integrations

None beyond NextAuth (session/JWT) and the Google Font (`Poppins`) loaded via `next/font/google` in the root layout.

### 3.7 Internal module dependencies

**Upstream:** [Authentication & Authorization](authentication-authorization.md) (session, `RolePageCode`, `ModuleCodes`).

**Downstream:** every UI-facing business module depends on this shell for routing, chrome, and the grid/modal component conventions — [Rider Management](rider-management.md), [Vehicle Management](vehicle-management.md), [Payroll Management](payroll-management.md), etc. all build their list screens on `grid-props` + `components/grid` and their forms on the shared modal shells.

### 3.8 Configuration & environment

`NEXTAUTH_SECRET` (session verification inside middleware, via `getToken`), `NEXTAUTH_URL`. See [architecture-overview.md](architecture-overview.md) for the full environment table.

### 3.9 Background jobs & workers

None, aside from client-driven polling intervals set per-hook in individual modules (e.g. [User Management](user-management.md)'s 5-second user-list refetch) — this shell does not itself schedule anything.

### 3.10 Events & messaging

None. `ToastProvider` (react-toastify, called through the `@/app/utils/toast` wrapper, which keeps the `toast.success(msg, { id, duration })` / `toast.promise(p, { loading, success, error })` call shape) is the closest thing to an app-wide event bus, but it's a one-way UI notification channel, not a message system.

### 3.11 Authentication & authorization

This module is where UI-side authorization is *implemented* (§2.3); see [Authentication & Authorization](authentication-authorization.md) for where it's *decided* (claims, roles, permission matrix).

### 3.12 Validation & error handling

`(pages)/layout.tsx` is the backstop: if `getServerSession` returns no session, it `redirect()`s server-side before any client code runs — a second, server-rendered check behind the edge middleware's own session check, so a request that somehow bypassed middleware still cannot render a protected page without a session (though it could still, per the substring-matching caveat in §2.3, render a page the session lacks fine-grained permission for, as far as this shell alone is concerned — individual pages/components are expected to layer `useHasPermission` on top for that).

### 3.13 Logging & observability

None beyond `console.log("API token expired")` in the NextAuth `getIsTokenValid` helper (see [Authentication & Authorization](authentication-authorization.md)). React Query Devtools are mounted in development only.

### 3.14 Design patterns & architectural decisions

- **Route groups as layout scoping**, a standard Next.js App Router pattern, used here specifically to give `(pages)` a server-side auth gate that `(auth-pages)` deliberately lacks.
- **Convention-over-configuration grid building** — every feature module supplies a `buildXColumnDefs()` function with a consistent signature, letting `components/grid` renderers be shared across otherwise-unrelated domains (e.g., `status-bar.tsx` is generic enough to back both rider status and helpdesk status presentations in different `grid-props` files).
- **Clickable-row hover bar** — a list whose rows open something (`Grid`'s `onRowClicked`; hover is switched off otherwise) shows a 3px primary-colour bar at the row's left edge on hover. It is one rule in `styles/global.css` (`.ag-row::before`, sticky so it survives sideways scrolling), so it applies to every module. Since AG Grid 36 a row is a flex container, which made that bar the only shrinkable item: it collapsed to nothing on any list whose columns fill the row or that has a pinned-left column (seen on Mandoob Activities; the Rider list was affected too), and on the remaining lists it pushed the cells 3px out of line with their headers. Fixed 2026-10-13 with `flex: none` + `margin-right: -3px`; checked against the real grid bundle in a headless browser (columns filling the row, spare room, pinned-left with sideways scroll, scrolled without pinning).
- **Three-tier, non-unified permission checking** (§2.3) is itself a de facto architectural decision (or its accumulated absence) worth naming: there is no single `hasModuleAccess(module)` utility that `middleware.ts`, `sidebar.tsx`, and `useHasPermission` all call — each reimplements the check.

## 4. Risk & improvement analysis

### 4.1 Edge cases & failure scenarios

- Adding a new page without a matching `RolePageCode` entry silently locks it behind a sign-in redirect for every user, including Admins — this fails safe (denies access) rather than failing open, but the failure mode looks identical to a genuine auth problem, which could cost debugging time.
- The `/payslip/` bypass (§2.3) does not verify the requester owns the payslip being viewed — any authenticated session can view any payslip URL if they know or guess the ID pattern, since module-permission checking is skipped entirely for that path segment, and the identity check (if any) is left to the page/API itself. [Inferred — this shell only establishes that the *route* is reachable; whether [Payroll Management](payroll-management.md)'s API additionally scopes payslip data by rider was not traced here]

### 4.2 Known limitations

- Three separate, independently-coded permission-checking implementations (§2.3) with no shared utility — a change to the permission string format (e.g., adding a fourth permission type, or changing the delimiter) requires updating three call sites correctly.
- The substring `.includes()` matching in `middleware.ts` and `sidebar.tsx` is fragile against future module-code collisions (§2.3) — currently safe by coincidence of naming, not by design.
- `RolePageCode` is a hand-maintained parallel structure to the actual folder-based routing — no build-time check confirms every route under `(pages)`/`(details)` has a corresponding entry.

### 4.3 Security considerations

The `/payslip/` middleware bypass (§4.1) is the most concrete finding here: it trades module-permission enforcement for reachability, with no compensating identity check visible in this layer. Whether that's actually exploitable depends on authorization inside [Payroll Management](payroll-management.md)'s API endpoints, which — per the platform-wide finding in [architecture-overview.md](architecture-overview.md) — do not check caller identity against the resource being requested for `GET api/payroll/{id}` beyond `[Authorize]`. Combined, this suggests any authenticated user (or even a Rider account) who knows or enumerates a payslip ID could view another rider's payslip.

### 4.4 Performance considerations

Every `(pages)` request pays for a server-side `getServerSession` call plus the edge middleware's own `getToken` call — two independent session reads per navigation. [Inferred] Not necessarily expensive (both read the same cookie/JWT rather than hitting the database), but redundant.

### 4.5 Potential improvements

**Quick wins:**
- Extract a single shared `hasModulePermission(permissions, module, type?)` utility and use it in all three enforcement points.

**Medium effort:**
- Replace substring `.includes()` checks with exact segment matching (split on `.` and compare the module portion) to remove the latent collision risk.
- Add an identity check to whatever the `/payslip/[id]` page/API does, rather than relying on route-level bypass alone.

**Major refactors:**
- Generate `RolePageCode` (or validate it in CI) from the actual App Router file tree, so new pages can't silently end up unreachable or unintentionally unguarded.

## 5. Summary

- Owns Next.js routing structure, session-gated layouts, and the shared grid/modal presentation framework every business module builds on.
- Implements UI-side authorization independently in three places (`middleware.ts`, `sidebar.tsx`, `useHasPermission`), each with a slightly different matching rule, all currently consistent only by coincidence.
- `RolePageCode` is a hand-maintained route table; anything missing from it fails closed (redirects to sign-in) rather than failing open.
- `/Payslip/[id]` is explicitly exempted from module-permission checks at the middleware layer, with no visible compensating identity check at this layer.
- React Query is configured globally with `retry:false`/`refetchOnWindowFocus:false`, inherited by every hook in every module unless overridden.
- No shared authorization utility exists; a permission-model change requires touching three independent call sites.

## Design system (2026-10-13)

The visual scale lives in one place: the `@theme` / `:root` blocks of `src/app/styles/global.css`. Code that can't use Tailwind utilities (the Ant Design theme, chart props) reads the same values from `src/app/constants/design-tokens.ts` — change the two together. Don't write arbitrary values (`text-[12.5px]`, `rounded-[14px]`, `hover:bg-[#e04a00]`); use the token.

| Token | Values |
|---|---|
| Type (px) | `text-2xs` 11 · `text-xs` 12 · `text-body` 13 (form controls, grids, dense UI) · `text-sm` 14 · `text-base` 16 · `text-lg` 18 · `text-xl` 20 · `text-2xl` 24 · `text-3xl` 30. Font: Poppins everywhere. |
| Brand | `bg-primary` / `text-primary` (`#ff5200`), `hover:bg-primary-hover` (`#e04a00`) |
| Radius | `rounded-lg` 8 (controls, buttons) · `rounded-xl` 12 (cards) · `rounded-2xl` 16 (modals) · `rounded-full` (pills) |
| Control height | `--control-h-sm` 32 (dense: grid toolbars, row actions) · `--control-h` 40 (forms, `Button`, search) · `--control-h-lg` 44 (touch) |
| Elevation | `shadow-xs` (resting) · `shadow-sm` · `shadow-card` (cards) · `shadow-lg` / `shadow-xl` (menus, modals) |
| Page title | `text-2xl` (list pages and the dashboard); entity headers on detail pages `text-lg`; modal title `text-lg` |

Behaviour that now comes from shared code rather than each page:

- **Focus.** One orange 2px ring for keyboard focus on any `a`, `button`, `[role=button|tab|menuitem|option]` (`:where(...):focus-visible` in `global.css`, specificity 0 — a component's own focus style wins). Inputs keep their ring (`form-styles.ts`).
- **`Button`** (`components/button.tsx`): `md` and the default `fw` are 40px / 8px radius so a footer button sits level with the inputs above it (it was 46px / 12px); `sm` is 32px; disabled is a single 50% dim with no hover change.
- **Inputs** are 16px below the `sm` breakpoint (`max-sm:text-base` in `INPUT_BASE`), otherwise iOS Safari zooms the page on focus.
- **Navigation is real links.** `SidebarItem` renders `<Link href>` (with `aria-current="page"`) for pages and `<button aria-expanded>` for groups; the collapsed sub-item list is `inert`. The mobile drawer's `NavItem` and the sidebar profile block are `<button>`s. Previously all three were click-only `<div>`s — unreachable by keyboard, unnamed to screen readers, and not openable in a new tab.
- **Pagination** buttons carry names (`First page`, `Previous page`, `Page 3`, …) and `aria-current` on the active page; row-action icons are 32px.

Not changed (judgement calls): the red expiry chips on the Riders page stay saturated — using colour only for meaning is the stated UI preference, but which statuses deserve it is a product decision; the status-radio pills (`h-9`) and alert chips are chip-sized, not form controls.

## GenericPage — activity log and audit columns (2026-10-24, bug sheet #42)

- `activityModule` — shows the module's *Activity log* button (Admins only) next to the page actions. See [Activity history](activity-history.md).
- `showAuditColumns` — adds Created By / Updated By (and the two dates, hidden) before the grid's Actions column.

## UI standards clean-up (2026-10-27, UI only)

A scan of the UI against the design standards in `styles/global.css` found drift; it was fixed without changing behaviour. The standards (all defined in `global.css`, mirrored for JS in `constants/design-tokens.ts`) are now:

- **Type** 11 / 12 / 13 / 14 / 16 / 18 / 20 / 24 / 30 px (`text-2xs` … `text-3xl`); no arbitrary `text-[Npx]` except fixed illustrations (the vehicle plate artwork).
- **Radius** `md` 6 (compact: icon buttons, chips, controls ≤ 32px) · `lg` 8 · `xl` 12 · `2xl` 16 · `full`. No bare `rounded`, no `rounded-3xl`; `rounded-sm` only for legend swatches and print/PDF layouts.
- **Elevation** `shadow-sm` (small raised control) · `shadow-card` · `shadow-popover` (menus, dropdowns, tooltips, toasts) · `shadow-modal` (dialogs, side panels). Print / PDF output (receipt, payslip) keeps plain shadows.
- **Colour** brand orange is `primary` / `primary-hover` only (`#DC552C` and `orange-*` stand-ins are gone); `bg-scrim` is the dimmer behind dialogs; `text-series-blue` matches the first chart series. Status badges take their colours from `constants/status-tones.ts` (success / info / warning / danger / neutral); task status and the quick-assign badge use it, the other badges are still to migrate (see `status-badge-design-system.md`).
- **Grey text** helper text is `gray-500` or darker (4.8:1 on white); `gray-400` is for placeholders, disabled states and decorative icons.
- **Small uppercase labels** use the `label-caps` utility (11px, semibold, 0.06em tracking), not hand-written class lists.
- **Titles** page title `text-2xl font-semibold tracking-tight text-gray-900`; record/identity header `text-lg font-semibold tracking-tight text-balance`.
- **Dialogs** no `window.confirm` / `alert` — leaving an edited Partner Company or Rider page, deleting a vehicle and a failed payslip PDF now use `AlertModal` / `UnsavedChangesModal` / a toast.
- **Touch** `Button` and `HeaderButton` grow one step on coarse pointers (`pointer-coarse:`); actions that only appeared on hover (delete on remarks, ticket attachments, image tiles) are always visible on touch.
- **Keyboard** clickable `div`s were given a role, `tabIndex` and Enter/Space handling (mobile nav dropdown and profile row, image upload box, multi-select options, vehicle assignment rows, the "reset password" tick box is now a real checkbox button).

Known remaining: grid row-action icons are still 32px on touch (the grid row height bounds them); the 11 per-module status/type badge components still choose their own hues; a few files another change set was editing at the time were not swept (`vehicle-rider-card`, `passport-request-modal` and others).

## Mobile top bar stays put (2026-10-27, UI only)

On a phone the top bar (`components/sidebar/mobile-view/top-nav.tsx`) is now `position: fixed` and the pages layout (`(pages)/layout.tsx`) is exactly one screen tall (`h-dvh`, body `overflow-hidden`; `main` has `mt-16`, `h-[calc(100dvh-4rem)]`, `overscroll-contain`). Before, the bar was a normal flex child and the body was `min-h-screen` (`100vh`), which on iPhone Safari is taller than the visible area while the address bar is showing — so the whole page could scroll and the bar slid away, leaving the fixed menu detached beneath it. The open menu is also capped to the screen (`max-h-[calc(100dvh-4rem)] overflow-y-auto`) so the profile / logout row stays reachable on short phones. Desktop (`md:`) layout is unchanged.

## No layout shift when the header counts load (2026-10-27, UI only)

The alert chips next to a list page's title (Vehicles: expired / due in 30 days / due in 31–60 days / available quota; Riders: work-permit, client-contract and Daftar expiry) used to be replaced, while loading, by a grey placeholder of a different size — so when the counts arrived the header grew (about 32px on a normal laptop width) and the search box and the whole table jumped down. `AlertChip` / `ComplianceAlertsMenu` now take `loading`: the chips are drawn in their final shape (icon, title, count box, caret) with a shimmering number, disabled until the data is there, so nothing moves. The Riders page also no longer flashes "All compliance items are up to date" before its counts load. The Sales Cash summary placeholders are now 34px tall like the strip they stand in for (32px + border). Measured with the requests held back: title, buttons, search box and table moved 0px at 1776 / 1420 / 1100 / 768 / 375px on Vehicles and 1440 / 1100 / 375px on Riders; Leave, Car EMI, Partner Company, Help Desk and Passport Request were already stable.

## Remembered filters and column choices (Milestone 2 bugs #21 and #5, 2026-11-01)

- **Column choices** — the *Columns* menu on every `GenericPage` grid now saves what the user turns on or off in `localStorage` (`cag-grid-columns:<route>:<title or columnStateKey>`), and the grid applies it after a refresh. Only toggled columns are stored (key = `colId` → `field` → header), so a column a page hides by default stays hidden until turned on. Two grids on one route with the same title pass `columnStateKey` (Leave's *Vacation Overdue* tab, the Shift Report's two views).
- **Filters** — `GenericPage` prop `persistFilters` keeps the Filter-modal filters in `localStorage` (`cag-grid-filters:<route>`) until the user clears them (*Reset all filters* clears the stored copy too). Used by Company Expenses and Mandoob Activities, which lost their filters on a refresh or a trip to a record and back; Rider / Vehicle / Partner Company already kept theirs (`useServerGridState`). Company Expenses also keeps its month, Mandoob its due-date range and summary card (a `?bucket=` link still wins).
- Shared hook: `hooks/use-persistent-state.ts` (restores after mount so server and client HTML match; blocked or full storage is ignored).
