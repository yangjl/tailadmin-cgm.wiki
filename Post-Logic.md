## Here’s how the current dashboard/blog pieces fit together.

### File structure

#### `app/dashboard/layout.tsx`
- Server layout for all dashboard pages.
- Calls auth(), redirects to “/” if not signed in.
- Derives role from session.user.role, passes isAdmin and role to nav components.

[layout.tsx](vscode-file://vscode-app/private/var/folders/wf/cw083g0n0h34l1y437bdw0h5jslh10/T/AppTranslocation/622606C6-0051-4771-9683-451A9836D77A/d/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Server layout for the admin area.
Enforces admin-only: if role !== 'admin' it redirects to /dashboard.
Renders an Admin sidebar with links like Approvals, Blog Posts, Mentor Applications.
Important: this guard blocks organizers from any /dashboard/admin/... route.
[page.tsx](vscode-file://vscode-app/private/var/folders/wf/cw083g0n0h34l1y437bdw0h5jslh10/T/AppTranslocation/622606C6-0051-4771-9683-451A9836D77A/d/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html)
“My Posts” list for the signed-in user.
Shows View, and for admins or organizers (pending/rejected only) also Edit and Delete.
View currently links to /dashboard/admin/posts/[id].
Edit links to /dashboard/posts/new?edit=ID to avoid the admin-only layout.
[page.tsx](vscode-file://vscode-app/private/var/folders/wf/cw083g0n0h34l1y437bdw0h5jslh10/T/AppTranslocation/622606C6-0051-4771-9683-451A9836D77A/d/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html)
New-or-Edit page (combined).
Reads searchParams.edit; if present, loads the post and prefills the form; otherwise creates a new post.
Submits to server actions in app/dashboard/admin/posts/actions.ts.
Hides status dropdown unless admin.
[page.tsx](vscode-file://vscode-app/private/var/folders/wf/cw083g0n0h34l1y437bdw0h5jslh10/T/AppTranslocation/622606C6-0051-4771-9683-451A9836D77A/d/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Admin/Organizer edit page for a specific post.
Awaits params (Next.js App Router dynamic params use a Promise) and loads the post by id.
Allows organizers to edit content/meta, but only admins see Approve/Reject and Status select.
Note: because this route is under /dashboard/admin, the [layout.tsx](vscode-file://vscode-app/private/var/folders/wf/cw083g0n0h34l1y437bdw0h5jslh10/T/AppTranslocation/622606C6-0051-4771-9683-451A9836D77A/d/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) will currently redirect organizers away from it. That’s why the organizer Edit link goes to the non-admin “new” page with ?edit=ID.
[actions.ts](vscode-file://vscode-app/private/var/folders/wf/cw083g0n0h34l1y437bdw0h5jslh10/T/AppTranslocation/622606C6-0051-4771-9683-451A9836D77A/d/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Server actions with role checks and cache invalidation:
adminCreatePost: allows admin + organizer (requireManagerOrThrow). Parses fields with zod, converts Markdown to HTML (marked + sanitize-html), sets status (default pending), inserts to DB, revalidates paths, redirects (honors a redirectTo hidden field if provided).
updatePost: allows admin + organizer. Only admin can change status. Updates content + meta, revalidates, redirects (honors redirectTo).
deletePost: allows admin + organizer. Deletes, revalidates, redirects (honors redirectTo).
approvePost/rejectPost: admin-only. Sets status and revalidates.
components/dashboard-layout/*
DesktopNav, MobileNav, NavItem, DashboardBreadcrumb. Role-aware visibility (e.g., Posts visible to admin/organizer). Tooltip-based nav items.
[Avatar.tsx](vscode-file://vscode-app/private/var/folders/wf/cw083g0n0h34l1y437bdw0h5jslh10/T/AppTranslocation/622606C6-0051-4771-9683-451A9836D77A/d/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Generic avatar component using next/image with sizes and optional status indicator.
Auth model and role checks

auth() is called server-side (App Router). If no session, pages/layouts redirect to login or dashboard as appropriate.
Roles are inferred from session.user.role. The code recognizes "admin", "organizer", "mentor", "user".
Guard patterns:
Dashboard layout: requires any signed-in user.
Admin layout: requires admin only (this is why organizers can’t access /dashboard/admin routes).
Actions: requireManagerOrThrow allows admin + organizer; requireAdminOrThrow allows only admin.
Post lifecycle and logic

Create post (adminCreatePost)
Allowed for admin + organizer.
Validates inputs (zod), converts Markdown to HTML via marked, sanitizes via sanitize-html.
Status typically defaults to pending for organizers (admins can supply it).
Inserts to db.posts with a rich meta blob (category, tags, place, time, meetingLink, speaker info, abstract).
Revalidates: /blog (public listing), /dashboard/admin/posts, /dashboard/posts.
Redirects to redirectTo if provided (e.g., back to My Posts); otherwise to the role-appropriate page.
Edit post (updatePost)
Allowed for admin + organizer.
Organizers can edit content/meta; only admins can change status.
On success revalidates the same paths and redirects (honors redirectTo).
In UI, organizers only see Edit/Delete for pending/rejected posts in “My Posts”.
Approve/Reject post (approvePost/rejectPost)
Admin-only actions exposed on the admin edit page.
Update status, revalidate cache, redirect.
Public blog pages
The server actions call revalidatePath("/blog"), so the public site lives under the /blog route (e.g., app/blog or app/(site)/blog). Only approved posts should be rendered publicly there.
If you share the exact file path(s) for the public blog pages, I can confirm the filtering and data-loading (commonly: list shows only approved; detail fetches by id/slug and 404s if not approved).
Key gotchas to be aware of

Organizer access to edit pages
Because [layout.tsx](vscode-file://vscode-app/private/var/folders/wf/cw083g0n0h34l1y437bdw0h5jslh10/T/AppTranslocation/622606C6-0051-4771-9683-451A9836D77A/d/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) blocks non-admins at /dashboard/admin, organizers must use the non-admin editor (/dashboard/posts/new?edit=ID). That’s why your Edit button in My Posts points to the New page with an edit query.
If you prefer organizers to use the /dashboard/admin/posts/[id] page, relax the admin/layout guard for that subtree (e.g., allow organizer when pathname starts with /dashboard/admin/posts).
Next.js dynamic params
In app router, params/searchParams can be provided as Promises by the framework; you already fixed admin/[id]/page.tsx to await params before destructuring.
If you want, I can:

Verify the /blog pages filter approved posts only, and wire up a public detail route.
Adjust admin layout so organizers can access only the posts editor under /dashboard/admin without opening the rest of the admin area.