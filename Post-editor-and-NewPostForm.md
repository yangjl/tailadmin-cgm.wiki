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
