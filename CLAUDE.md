# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Start both Next.js (Turbopack) and Convex dev servers together
npm run dev

# Build Next.js for production
npm run build

# Lint
npm run lint

# Format with Prettier
npm run format

# Open Convex dashboard
npm run dashboard
```

There is no test suite in this repository yet.

## Architecture

This is a full-stack AI note-taking app with RAG-based chatbot. Three distinct runtime environments exist — Next.js frontend, Convex backend functions, and Convex HTTP routes — each with their own module system and constraints.

### Backend: Convex (`convex/`)

Convex is the entire backend. It runs serverless functions with its own TypeScript environment (separate `convex/tsconfig.json`). The generated types in `convex/_generated/` are auto-produced by the Convex CLI and must not be edited manually.

**Function types matter** — Convex distinguishes:
- **Queries** (`query`): Read-only, reactive, cached. Used for `getUserNotes`.
- **Mutations** (`mutation`): Write DB. Used for `createNoteWithEmbeddings` (internal), `deleteNote`.
- **Actions** (`action`): Can call external APIs (e.g. OpenAI). Used for `createNote` (public) and `findRelevantNotes` (internal). Actions cannot directly read/write DB — they call internal queries/mutations.

**Schema** (`convex/schema.ts`):
- `notes`: `{ title, body, userId }` — indexed by `userId`
- `noteEmbeddings`: `{ content, embedding (float64[], 1536-dim), noteId, userId }` — vector index `byEmbedding` filtered by `userId`

**RAG flow**: User creates a note → `createNote` action generates OpenAI embeddings → stored in `noteEmbeddings`. At chat time, LLM calls the `findRelevantNotes` tool → embedding generated for the query → vector search on Convex (score threshold > 0.3) → relevant notes returned to LLM.

**Chat endpoint** (`convex/http.ts`): A Convex HTTP route (`POST /api/chat`) that uses Vercel AI SDK's `streamText()` with `gpt-3.5-turbo` and a `findRelevantNotes` tool. This is separate from Next.js API routes.

### Frontend: Next.js (`src/`)

Uses the App Router with two route groups:
- `(auth)/`: Public sign-in page
- `(main)/`: Protected notes pages with navbar

**Middleware** (`src/middleware.ts`) enforces authentication — redirects unauthenticated users from `/notes` to `/signin` and vice versa (30-day sessions).

**AI Chat** (`src/app/(main)/notes/ai-chat-button.tsx`): Uses `useChat()` from `@ai-sdk/react`. The transport hits the Convex HTTP endpoint (not a Next.js API route). Auth is passed as a Bearer token via `useAuthToken()` from `@convex-dev/auth/react`. Max tool call steps is 3.

**Convex client URL**: The `convex/http.ts` routes are served at the Convex `.site` domain (derived from `.cloud` URL). The frontend constructs this URL automatically.

### Embeddings (`src/lib/embeddings.ts`)

Uses Vercel AI SDK (`ai` package) with `text-embedding-3-small` (1536 dimensions). `generateEmbeddings()` splits text on double newlines before embedding — important when creating notes with multi-paragraph bodies.

## Key Conventions

**Prettier**: No semicolons, single quotes. Run `npm run format` before committing.

**shadcn/ui**: Components live in `src/components/ui/`. Add new shadcn components with `npx shadcn@latest add <component>` — do not hand-write them.

**Path aliases**: `@/*` maps to `./src/*`.

**Convex auth**: `@convex-dev/auth` with Password provider. The `convex/auth.config.ts` sets the Convex deployment domain as the auth provider.

**AI SDK version**: This project uses `ai` v5 alpha (`@ai-sdk/react`, `@ai-sdk/openai`). The API surface differs from stable v3/v4 — prefer `DefaultChatTransport`, `UIMessage`, and the v5 `useChat` options when working in this area.

## Environment Variables

Copy `.env.template` to `.env.local` and fill in:
- `CONVEX_DEPLOYMENT` — from Convex dashboard
- `NEXT_PUBLIC_CONVEX_URL` — from Convex dashboard
- `NEXT_PUBLIC_BASE_URL` — defaults to `http://localhost:3000`
- `OPENAI_API_KEY` — set in Convex dashboard environment variables (not in `.env.local`), used server-side by Convex actions
