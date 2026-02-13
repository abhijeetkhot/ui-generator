# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. It uses Claude AI to generate components through a chat interface, stores them in a virtual file system, and renders them in real-time using Babel transformation and import maps.

## Development Commands

```bash
# Initial setup (install deps + generate Prisma client + run migrations)
npm run setup

# Run development server (localhost:3000)
cd uigen && npm run dev

# Run tests
cd uigen && npm run test

# Run tests for a specific file
cd uigen && npm run test -- path/to/test.test.tsx

# Lint code
cd uigen && npm run lint

# Build for production
cd uigen && npm run build

# Reset database (WARNING: destructive)
cd uigen && npm run db:reset
```

Note: All npm commands must be run from the `uigen` directory.

## Architecture

### Virtual File System (`/src/lib/file-system.ts`)
- Core abstraction: `VirtualFileSystem` class manages an in-memory file tree
- Files are stored as a Map with path keys and FileNode values
- Never writes to disk during component generation
- Supports: create, read, update, delete, rename operations
- Serializes to JSON for database persistence

### AI Integration (`/src/app/api/chat/route.ts`)
The chat API endpoint orchestrates AI-powered component generation:
- Receives messages and current file system state
- Injects system prompt from `/src/lib/prompts/generation.tsx`
- Provides two tools to Claude AI:
  - **Code Editor** (internal: str_replace_editor): View, create, and edit files via string replacement
  - **File Manager** (internal: file_manager): Rename and delete files/directories
- Streams responses back to client
- Saves conversation + file state to database (for authenticated users)
- Note: Tool display names in UI differ from internal API tool IDs for user-friendliness

### Preview System (`/src/components/preview/PreviewFrame.tsx` + `/src/lib/transform/jsx-transformer.ts`)
Live component rendering pipeline:
1. JSX/TSX files transformed to JS using Babel in browser
2. Transformed code converted to blob URLs
3. Import map generated mapping file paths to blob URLs
4. Import map includes:
   - Third-party packages (via esm.sh)
   - Local files (blob URLs)
   - Path aliases (@/ -> root directory)
5. Preview HTML rendered in sandboxed iframe with import map
6. Entry point is `/App.jsx` (or first .jsx/.tsx file found)

### State Management (Contexts)
- **FileSystemContext** (`/src/lib/contexts/file-system-context.tsx`):
  - Wraps VirtualFileSystem with React state
  - Handles tool calls from AI (creates/updates files in response to AI actions)
  - Manages selected file, refresh triggers
- **ChatContext** (`/src/lib/contexts/chat-context.tsx`):
  - Manages chat messages and streaming
  - Integrates with Vercel AI SDK

### Database (`uigen/prisma/`)
- **IMPORTANT**: Always reference `uigen/prisma/schema.prisma` when doing database development or design
- SQLite with Prisma ORM
- Prisma client generated to `uigen/src/generated/prisma`
- Migration files in `uigen/prisma/migrations/`
- Models:
  - **User**: email, password (bcrypt hashed), projects relation
  - **Project**: name, userId (optional for anonymous), messages (JSON), data (JSON)
- Messages: Array of chat messages
- Data: Serialized VirtualFileSystem state

### Authentication (`/src/lib/auth.ts`)
- JWT-based auth using jose library
- Session stored in httpOnly cookie
- Anonymous users can create projects (userId: null)

## Key Patterns

### AI-Generated Components
- All components must have `/App.jsx` as root entry point
- Style with Tailwind CSS (v4), not inline styles
- Import aliases: Use `@/` for local imports (e.g., `@/components/Button`)
- No HTML files needed - App.jsx is the entry point

### File System Operations
When working with VirtualFileSystem:
- All paths are normalized (start with `/`, no trailing slash except root)
- Parent directories created automatically when creating files
- Renaming updates all child paths recursively for directories

### Testing
- Tests use Vitest with jsdom environment
- React Testing Library for component tests
- Test files follow pattern: `__tests__/[name].test.tsx`
- Mock VirtualFileSystem for isolated tests

## Important Constraints

1. **Node Compatibility**: Uses `node-compat.cjs` shim for Node.js built-ins (required by some dependencies)
2. **Turbopack**: Dev server runs with `--turbopack` flag
3. **React 19**: Uses new JSX transform (runtime: "automatic")
4. **No File I/O**: Virtual file system never writes to disk during generation
5. **Import Map Limitations**: Preview only supports ESM packages available on esm.sh

## Common Gotchas

- Prisma client must be regenerated after schema changes: `npx prisma generate`
- Database migrations must be created after schema changes: `npx prisma migrate dev`
- Preview errors often come from missing imports or syntax errors in transformed code
- File system state must be serialized without Map objects (use serialize/deserialize methods)
- AI tools receive VirtualFileSystem instance - changes are immediately reflected in preview
