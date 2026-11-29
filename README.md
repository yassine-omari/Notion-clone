# Notion clone

A block-based editor inspired by Notion. Pages are made of blocks you create, convert and delete from the keyboard, and the content saves itself as you type.

**Live:** [notion-clone-roan-two.vercel.app](https://notion-clone-roan-two.vercel.app)

## Features

- **Block editor** with paragraphs, three heading levels, to-dos and bullet lists
- **Slash menu** (`/`) to insert or convert a block, filtered as you type
- **Keyboard editing:** `Enter` creates a new block, `Shift+Enter` adds a line break, `Backspace` on an empty block removes it
- **Autosave** with a debounced save after you stop typing
- **Workspaces and pages** in a sidebar, each with an optional emoji
- **Auth** with Supabase; route protection in `proxy.ts`

## How it's put together

- Page content is stored as a JSON array of blocks in a `jsonb` column. `lib/blocks.ts` validates that array before it reaches the editor, so malformed data is dropped instead of crashing the page.
- Writes go through Server Actions (`app/actions/`), and every action checks that the signed-in user owns the page or workspace first.
- The schema is defined with Drizzle (`db/schema/`), with migrations in `db/migrations/`.

## Built with

| | |
| :-- | :-- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| Auth | Supabase Auth (`@supabase/ssr`) |
| Database | PostgreSQL with Drizzle ORM |

## Running locally

```bash
npm install
npx drizzle-kit migrate
npm run dev
```

Create a `.env` file with:

| Variable | Purpose |
| :-- | :-- |
| `DATABASE_URL` | PostgreSQL connection string |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |
