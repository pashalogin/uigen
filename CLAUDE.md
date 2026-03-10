# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Development
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run start        # Start production server

# Database
npm run setup        # Initial setup: install deps + prisma generate + migrate
npm run db:reset     # Hard reset database (destructive)

# Testing & Linting
npm run test         # Run Vitest tests
npm run lint         # Run ESLint
```

The dev server requires `node-compat.cjs` (auto-included via `NODE_OPTIONS`). Set `ANTHROPIC_API_KEY` in `.env` to enable real AI generation; without it, the app uses a mock provider.

## Architecture

UIGen is a Next.js 15 (App Router) application where users describe React components in a chat interface and get live previews powered by Claude.

### Request Flow

1. User sends message → `/api/chat/route.ts` (streaming endpoint)
2. Server calls Claude via `@ai-sdk/anthropic` with two tools:
   - `str_replace_editor` ([src/lib/tools/str-replace.ts](src/lib/tools/str-replace.ts)): creates/modifies files
   - `file_manager` ([src/lib/tools/file-manager.ts](src/lib/tools/file-manager.ts)): CRUD on virtual FS
3. Tool calls mutate a **virtual file system** (in-memory, no disk I/O)
4. VFS state streams back to client → `PreviewFrame` renders component in iframe via Babel JSX transform

### Virtual File System

[src/lib/file-system.ts](src/lib/file-system.ts) — The core abstraction. Lives in browser memory, serialized as JSON in the Prisma `Project.data` field. All generated code lives here; `/App.jsx` is always the root entry point.

### Key Contexts

- [src/lib/contexts/chat-context.tsx](src/lib/contexts/chat-context.tsx) — Chat messages, streaming state, project ID
- [src/lib/contexts/file-system-context.tsx](src/lib/contexts/file-system-context.tsx) — VFS state shared between editor and preview

### Provider System

[src/lib/provider.ts](src/lib/provider.ts) — Returns either a Claude model (`@ai-sdk/anthropic`) or a `MockModel` when no API key is set. The mock returns static code samples so the app works without credentials.

### Authentication

JWT-based (`jose`) with 7-day sessions. Auth is optional — anonymous users can generate components; authenticated users persist projects to SQLite (Prisma). Middleware at [src/middleware.ts](src/middleware.ts) handles session validation.

### Database

SQLite via Prisma. Two models: `User` (email/password auth) and `Project` (stores chat history as `messages` JSON and VFS state as `data` JSON). Schema at [prisma/schema.prisma](prisma/schema.prisma).

### UI Layout

[src/app/main-content.tsx](src/app/main-content.tsx) — Three-panel resizable layout (`react-resizable-panels`):
- Left: Chat interface ([src/components/chat/](src/components/chat/))
- Center: Monaco code editor ([src/components/editor/](src/components/editor/))
- Right: Live preview iframe ([src/components/preview/PreviewFrame.tsx](src/components/preview/PreviewFrame.tsx))

### System Prompt

[src/lib/prompts/generation.tsx](src/lib/prompts/generation.tsx) — Instructs Claude to generate Tailwind-styled React components using `@/` import aliases, with `/App.jsx` as the required entry point.

## Tech Stack

- **Framework**: Next.js 15, React 19, TypeScript
- **AI**: Vercel AI SDK + `@ai-sdk/anthropic` (Claude)
- **Styling**: Tailwind CSS v4, shadcn/ui, Radix UI
- **Editor**: Monaco Editor (`@monaco-editor/react`)
- **JSX Transform**: Babel standalone (client-side, for live preview)
- **Database**: SQLite + Prisma ORM
- **Testing**: Vitest + Testing Library (jsdom)
- **Path alias**: `@/` maps to `src/`
