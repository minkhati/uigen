# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies and set up DB
npm run setup

# Development server (with Turbopack)
npm run dev

# Build for production
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/path/to/file.test.ts

# Reset DB
npm run db:reset
```

The dev server requires `node-compat.cjs` via `NODE_OPTIONS='--require ./node-compat.cjs'` — this is already baked into all npm scripts.

Set `ANTHROPIC_API_KEY` in `.env` to use real Claude; leave it empty to use the mock provider (returns static component code).

## Architecture

UIGen is an AI-powered React component generator. Users describe a component in a chat interface, Claude generates files in a virtual file system, and the result renders live in a preview pane.

### Request Flow

1. User sends a message via the chat interface
2. `FileSystemContext` serializes the current `VirtualFileSystem` state and POSTs to `/api/chat`
3. The API route deserializes the VFS, calls Claude (Haiku 4.5) via Vercel AI SDK with two tools
4. Claude streams text + tool calls back; the client processes tool calls to mutate the VFS
5. After streaming completes, the updated file system and messages are saved to the DB (authenticated users only)
6. `PreviewFrame` compiles and executes the generated React code live in the browser

### Virtual File System (`src/lib/file-system.ts`)

The core abstraction. An in-memory tree of files that gets serialized to JSON for persistence and deserialized on each request. All AI-generated code lives here — no actual disk writes.

### AI Tools (`src/lib/tools/`)

Two tools are given to Claude:
- **`str_replace_editor`** — create, view, and edit files (str-replace patches)
- **`file_manager`** — rename and delete files

Tool definitions live in `src/lib/tools/`; tool execution happens client-side inside `FileSystemContext`.

### Contexts (`src/lib/contexts/`)

- **`FileSystemContext`** — owns VFS state, handles streaming tool-call execution, manages selected file
- **`ChatContext`** — owns message list and chat input state

### Provider (`src/lib/provider.ts`)

Returns either the real Anthropic model (`claude-haiku-4-5`) or `MockLanguageModel` depending on whether `ANTHROPIC_API_KEY` is set. The mock returns a hardcoded component so the UI is testable without an API key.

### Database

Prisma + SQLite (`prisma/dev.db`). Reference `prisma/schema.prisma` for the authoritative data model. Two models:
- `User` — email + hashed password
- `Project` — stores `messages` and `data` (serialized VFS) as JSON blobs

### Authentication

JWT tokens in httpOnly cookies. Middleware at `src/middleware.ts` protects API routes. Anonymous usage (no login) is supported — file system state is held in client memory only, not persisted.

### Path Alias

`@/*` maps to `src/*` throughout the codebase.
