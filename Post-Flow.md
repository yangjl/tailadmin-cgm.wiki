#### Posts flow (admin + organizer)

- My posts: `app/dashboard/post/page.tsx`
- Shows View for all; Edit/Delete for admin or organizer (pending/rejected only)
- Create/Edit: `app/dashboard/post/new/page.tsx`
  - Combined page; uses searchParams.edit to prefill when editing
  - Organizers edit here to avoid admin-only layout
- Admin edit: `admin/post/[id]/page.tsx`
  - Admin sees Approve/Reject and Status; organizers can be blocked by admin layout guard

#### Server actions (admin/posts/actions.ts)

- adminCreatePost, updatePost, deletePost: admin + organizer
- Only admin can change status
- Markdown → HTML (marked) → sanitize-html (server-only)
- Revalidate paths/tags; honor redirectTo
- approvePost/rejectPost: admin-only


#### Notes and pitfalls

- Await dynamic APIs in server components:
- searchParams and params are Promises in App Router
- Keep sanitize-html on the server (import "server-only")
- Don’t use client hooks (usePathname, useState) in server layouts
- Sidebar hidden below sm breakpoint; use MobileNav there

#### Where to add new pages

- Admin-only: place under app/dashboard/admin/...
- Admin + organizer: place under app/dashboard/... (not under admin), and gate in the page/action with role checks via auth() and simple redirects

--------------
v0.2.0:

In the `Componenets/posts`

##### `NewPostForm.tsx`

#### `editor/`
PostFields and PreviewPanel.
Inputs remain uncontrolled (except content), and preview stays in sync via onInput + FormData.

You can now edit each piece independently without touching the main form.

#### change the action.ts for post:
actions.ts: only server actions; all logic moved out.
schemas.ts: owns Zod schemas.
helpers.ts: roles, guards, parsing utilities, markdown->HTML.
status.ts: status decision logic for create/update.
repo.ts: DB queries and mutations.
