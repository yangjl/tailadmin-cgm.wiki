# Overall layout


Here’s a concise recap of the dashboard layout and role logic.

#### Authentication and role

- `dashboard/layout.tsx` (server)
- Calls auth(); if no user, redirect("/")
- Reads `session.user.role → "admin" | "organizer" | "mentor" | "user" | null`
- Wraps children with Providers and RoleProvider (client) so role is available via useRole()

#### Layout skeleton

- Left fixed sidebar: DesktopNav (hidden on small screens)
- Top bar: MobileNav (sheet menu), DashboardBreadcrumb (dynamic), SearchInput, User
- Content area: section renders the current page
- Analytics at the bottom

#### Role sharing and nav `@/componenets/dashboard-layout`

- RoleProvider (client) exposes `useRole()`
- `nav-config.ts` holds a single NAV array: { key, label, href, roles: ["all" | role] }
- `getNavItems(role)` filters items by role
- `DesktopNav` and `MobileNav` call `useRole() + getNavItems(role)` and render from the same config
- `IconFor` receives navKey (not key) to avoid React’s reserved prop issue
- Icons: lucide-react; logo served from [logo.svg]

#### Admin-only subtree

- `admin/layout.tsx` (server)
- If `role !== "admin", redirect("/dashboard")`
- Any route under `/dashboard/admin` is admin-only by design



------------------

Date: August 18: v0.2.0

Here’s how the dashboard layout works end-to-end.

#### Route: `dashboard/layout.tsx` (Server Component)

- Auth-gates the entire /dashboard tree: calls auth(); if no user, redirect("/").
- Derives role and isAdmin, then renders the dashboard shell.
- Shell structure: (need to be revised)
<main className="flex min-h-screen w-full flex-col bg-muted/40"> - <DesktopNav isAdmin role /> fixed on the left (hidden on small screens). - Content column (sm:pl-14 to clear the sidebar): - Header row: <MobileNav isAdmin />, <DashboardBreadcrumb />, Search, User. - <section>{children}</section> where each page renders its content. - <Analytics /> at the bottom.


### `/components/dashboard-layout`

```
import { DesktopNav, MobileNav, DashboardBreadcrumb } from '@/components/dashboard-layout'
```

#### Sidebar: `DesktopNav.tsx` (Client)

- Props: isAdmin (boolean), role ("admin" | "organizer" | "mentor" | "user" | null).
- Responsive: hidden on small screens (hidden sm:flex); it’s a fixed left aside.
- Menu items:
  - Everyone: Dashboard, Profile, Orders, Mentor.
  - Organizers + Admins: Posts (canSeePosts = isAdmin || role === "organizer").
  - Admin only: Admin, Products, Customers, Analytics.
  - Uses NavItem for consistent link, tooltip, and sr-only label.
  - Logo served from /public/icons/logo.svg.

#### Mobile menu: `MobileNav.tsx` (Client)

- Sheet-based drawer opened by a hamburger button in the header.
- Duplicates relevant links for small screens.

#### Breadcrumb: `DashboardBreadcrumb.tsx` (Client)

- Uses usePathname to build “Dashboard > … > …” from the current URL segments.

#### Session/UI providers

- The app’s Providers (with SessionProvider) wrap the layout so User and header pieces can read session on the client.


----

Common checks

- If the sidebar “disappears,” view above the sm breakpoint or use the MobileNav on small screens.
- Ensure DesktopNav/MobileNav are imported and rendered in app/dashboard/layout.tsx.
- Make sure [logo.svg] exists and paths match.
- Only client components use hooks like usePathname; the server layout must not.