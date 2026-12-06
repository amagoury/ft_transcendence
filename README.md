*This project has been created as part of the 42 curriculum by \<login1\>, \<login2\>, \<login3\>, \<login4\>, \<login5\>.*

# ft_transcendence — Atelier

> **Status:** planning. This README describes the planned architecture, the module plan and how the work is split. Sections marked *(to fill in)* get completed as the project moves along.

## Description

**Atelier** is a web platform for artists to share their work and for art lovers to discover it. Artists upload artworks, organize them into **galleries** (solo or shared with other artists), and build a public profile. Visitors browse, follow artists, comment, and chat with each other. An **AI art assistant** helps users write artwork descriptions, get feedback on a piece, or brainstorm ideas.

The platform is available in **English, Arabic and Indonesian**, with a fully mirrored right-to-left layout for Arabic.

### Key features

- Sign up / log in with email + password, or with OAuth (42 / GitHub / Google)
- User profiles with avatar, bio, portfolio, friends and online status
- Image upload with client/server validation, upload progress, preview and deletion
- Galleries (organizations): create, edit and delete galleries, invite or remove member artists, curate artworks together
- Comments and likes on artworks
- Direct messages between users
- AI art assistant chatbot with streamed responses
- Language switcher (EN / AR / ID) with full RTL support
- *(bonus)* Real-time chat and presence over WebSockets
- *(bonus)* Public REST API secured with API keys, rate-limited and documented
- Privacy Policy and Terms of Service pages, linked from the footer

## Instructions

### Prerequisites

- Docker ≥ 24 and Docker Compose v2
- Make (optional, for shortcuts)
- For local development without Docker: Node.js 22 LTS and pnpm 9
- OAuth credentials (42 intra / GitHub / Google) and an [OpenRouter](https://openrouter.ai) API key (see `.env.example`)

### Run

```bash
cp .env.example .env      # fill in the real values, never commit .env
docker compose up --build # single command: builds and starts every service
```

Then open **https://localhost** (self-signed certificate in development, accept the browser warning).

### Services

| Service | Purpose |
|---|---|
| `nginx` | Reverse proxy, TLS termination (HTTPS only, HTTP redirects to HTTPS) |
| `app` | Next.js app: frontend pages, API route handlers, Socket.IO server |
| `db` | PostgreSQL 16 |

### Local development

```bash
pnpm install
docker compose up db -d
pnpm prisma migrate dev
pnpm dev
```

## Team Information

5 members: **2 frontend**, **3 backend**. Everyone writes TypeScript in the same Next.js codebase, so anyone can review or pick up any part.

| Member | Role(s) | Responsibilities |
|---|---|---|
| \<login1\> | **Product Owner** + Frontend Dev | Owns the product vision and backlog, validates finished features. Builds the design system, layout, i18n/RTL, gallery and artwork pages. |
| \<login2\> | Frontend Dev | Builds auth pages, profiles, friends, chat UI, chatbot UI, upload UI, legal pages. |
| \<login3\> | **Tech Lead** + Backend Dev | Defines the architecture and conventions, reviews critical PRs. Owns Docker/nginx/HTTPS, Prisma schema and authentication. |
| \<login4\> | **Project Manager** + Backend Dev | Runs meetings, tracks progress and blockers. Owns users/friends/chat backend and file storage. |
| \<login5\> | Backend Dev | Owns galleries (organizations) and permissions, LLM integration and the public API. |

## Project Management

- **Work split:** each module has one frontend owner and one backend owner (see [Modules](#modules)). They agree on the API contract (Zod schemas in `src/lib/validation`) before building, so both sides can work in parallel.
- **Meetings:** weekly planning/sync (backlog review, task assignment), short async stand-up on Discord in between.
- **Tasks:** GitHub Projects board fed by GitHub Issues, one issue per feature, labelled by module (`[WEB]`, `[UM]`, `[AI]`, `[AC]`).
- **Git workflow:** `main` is protected. Feature branches (`feat/gallery-crud`, `fix/rtl-navbar`…), pull requests with at least one review, conventional commit messages.
- **Communication:** Discord (team server with channels per area: `#frontend`, `#backend`, `#general`).

### Milestones

1. **Foundation:** Next.js scaffold, Docker + nginx + HTTPS, Prisma schema, email/password auth, design system, i18n skeleton.
2. **Core:** profiles, friends, image upload, galleries, artworks, comments/likes.
3. **Social + AI:** chat, AI assistant, OAuth, full translations and RTL pass.
4. **Bonus + polish:** real-time WebSockets, public API, legal pages, accessibility/responsive pass, README completion.

## Technical Stack

One language (**TypeScript**) and one framework (**Next.js**) across the whole stack, so the 5 members share the same tools, types and validation code.

| Layer | Technology | Why |
|---|---|---|
| Frontend | Next.js 15 (App Router), React 19, TypeScript | One framework for UI and API, server components, file-based routing |
| Styling | Tailwind CSS (+ shadcn/ui components) | Fast to build with; logical utilities (`ms-*`, `pe-*`, `start-*`) make RTL mirroring easy |
| Backend | Next.js Route Handlers + Server Actions | Same codebase and types as the frontend |
| Real-time | Socket.IO on a custom Next.js server (`server.ts`) | Next.js route handlers can't hold WebSocket connections, so the app runs on a small custom Node server |
| Database | PostgreSQL 16 | Relational data (users, friendships, galleries, memberships) fits a relational DB well; strong constraints and transactions keep concurrent writes safe |
| ORM | Prisma | Type-safe queries, declarative schema, migrations |
| Auth | Auth.js (NextAuth v5) | Credentials (argon2-hashed passwords) + OAuth providers in one library |
| Validation | Zod | Same schemas validate forms on the client and requests on the server |
| i18n | next-intl | Locale routing (`/en`, `/ar`, `/id`), message catalogs, sets `dir="rtl"` for Arabic |
| AI | Vercel AI SDK + OpenRouter (`@openrouter/ai-sdk-provider`) | One API key gives access to many models (including free ones); switching models only means changing `OPENROUTER_MODEL` in `.env`; the AI SDK handles streaming |
| Files | Local Docker volume + `sharp` | Image validation, thumbnails, metadata stripping |
| Public API docs | OpenAPI 3 + Swagger UI | Auto-generated docs from Zod schemas |
| Infra | Docker Compose, nginx | Single-command deployment, HTTPS |

## Database Schema

*(planned, may change during development)*

```mermaid
erDiagram
    User ||--o{ Account : "OAuth accounts"
    User ||--o{ Friendship : requests
    User ||--o{ Artwork : creates
    User ||--o{ GalleryMember : "member of"
    Gallery ||--o{ GalleryMember : has
    Gallery ||--o{ GalleryArtwork : contains
    Artwork ||--o{ GalleryArtwork : "shown in"
    Artwork ||--|| File : image
    User ||--o{ File : uploads
    Artwork ||--o{ Comment : has
    Artwork ||--o{ Like : has
    User ||--o{ Message : sends
    Conversation ||--o{ Message : contains
    Conversation ||--o{ ConversationMember : has
    User ||--o{ AiChat : owns
    AiChat ||--o{ AiMessage : contains
    User ||--o{ ApiKey : owns
```

| Table | Key fields |
|---|---|
| `User` | `id` (cuid), `email` (unique), `passwordHash?`, `username` (unique), `displayName`, `bio`, `avatarFileId?`, `locale`, `lastSeenAt`, `createdAt` |
| `Account` | `userId`, `provider`, `providerAccountId` (OAuth links, Auth.js) |
| `Friendship` | `requesterId`, `addresseeId`, `status` (`PENDING`/`ACCEPTED`), unique pair |
| `Gallery` | `id`, `name`, `slug` (unique), `description`, `coverFileId?`, `visibility` (`PUBLIC`/`PRIVATE`) |
| `GalleryMember` | `galleryId`, `userId`, `role` (`OWNER`/`CURATOR`/`ARTIST`), unique pair |
| `Artwork` | `id`, `authorId`, `title`, `description`, `medium`, `year?`, `fileId`, `createdAt` |
| `GalleryArtwork` | `galleryId`, `artworkId`, `position`, `addedById` |
| `File` | `id`, `ownerId`, `path`, `mimeType`, `size`, `width`, `height`, `createdAt` |
| `Comment` / `Like` | `artworkId`, `userId`, `body` (comment), unique pair (like) |
| `Conversation` / `ConversationMember` / `Message` | 1-to-1 DMs: `senderId`, `body`, `createdAt`, `readAt?` |
| `AiChat` / `AiMessage` | Chatbot history: `role` (`user`/`assistant`), `content` |
| `ApiKey` | `ownerId`, `keyHash`, `prefix`, `lastUsedAt`, `revokedAt?` |

## Modules

**Core: 15 points** (14 required + 1 buffer). **Bonus: +4 points** (max 5 counted).

| # | Module | Category | Type | Pts | Frontend owner | Backend owner |
|---|---|---|---|---|---|---|
| 1 | Framework for frontend + backend (Next.js) | WEB | Major | 2 | \<login1\> | \<login3\> |
| 2 | Standard user management & authentication | UM | Major | 2 | \<login2\> | \<login3\>, \<login4\> |
| 3 | User interaction (chat, profiles, friends) | WEB | Major | 2 | \<login2\> | \<login4\> |
| 4 | Remote authentication with OAuth 2.0 | UM | Minor | 1 | \<login2\> | \<login3\> |
| 5 | Multiple languages (EN, AR, ID) | AC | Minor | 1 | \<login1\> | \<login5\> |
| 6 | Right-to-left language support (AR) | AC | Minor | 1 | \<login1\> | — |
| 7 | Organization system (galleries) | UM | Major | 2 | \<login1\> | \<login5\> |
| 8 | LLM system interface (AI art assistant) | AI | Major | 2 | \<login2\> | \<login5\> |
| 9 | File upload and management | WEB | Minor | 1 | \<login1\>, \<login2\> | \<login4\> |
| 10 | ORM (Prisma) | WEB | Minor | 1 | — | \<login3\> |
| | **Core total** | | | **15** | | |
| B1 | Public API | WEB | Major | 2 | — | \<login5\> |
| B2 | Real-time features (WebSockets: chat, presence) | WEB | Major | 2 | \<login2\> | \<login4\> |
| | **Total with bonus** | | | **19** | | |

### How each module is planned

1. **Next.js (frontend + backend).** Next.js counts as both only if we use both sides, so all pages *and* all backend logic (route handlers in `src/app/api`, server actions) live in the same Next.js app. No separate Express server.
2. **Standard user management.** Edit profile (display name, bio, username), avatar upload with a default avatar, add friends, online status (from `lastSeenAt`, live with B2), public profile page.
3. **User interaction.** Basic chat (1-to-1 DMs stored in DB), profile view of other users, friends system (send/accept/remove requests, friends list). Artwork comments and likes add to the social side of the platform.
4. **OAuth 2.0.** Auth.js providers for 42 intra and GitHub (Google optional). An OAuth login is linked to an existing account if the email matches.
5. **Multiple languages.** next-intl with `messages/en.json`, `messages/ar.json`, `messages/id.json`. Every user-facing string goes through `t()`, including validation errors and emails. Language switcher in the navbar; the user's choice is saved in their profile.
6. **RTL.** `<html dir="rtl">` for Arabic, Tailwind logical properties everywhere (no `ml-*`/`left-*`), mirrored icons (arrows, chevrons), Arabic font. Checked page by page.
7. **Organization system → Galleries.** A gallery is an organization: users create, edit and delete galleries; owners add and remove member artists; members create, read and update content inside it (add their artworks, reorder, edit descriptions) depending on their role (`OWNER` / `CURATOR` / `ARTIST`).
8. **LLM interface → AI art assistant.** Chat page where users ask for help: write a description or title for an artwork, get feedback, art history questions, ideas. Responses are **streamed** (AI SDK). Per-user **rate limiting** (e.g. N messages/minute), proper error handling (provider down, timeout, content too long) shown in the UI. Calls go through **OpenRouter** from the server only (the API key never reaches the browser). The default model is a free one (`:free` suffix) for development; prompts are sent to a third party, which the Privacy Policy states.
9. **File upload.** Supports images (JPEG, PNG, WebP, GIF) for artworks and avatars, plus PDF for artist portfolios/CVs. Type, size and format checked on the client and the server (magic bytes, not just the extension). Files are stored outside the public folder and served through an access-controlled route (private gallery → members only). Preview before upload, progress bar, delete.
10. **ORM.** Prisma schema + migrations, used for every database access.

**Bonus**

- **B1. Public API.** `/api/v1/...` routes authenticated with a user-generated API key (sent as `X-API-Key`, stored hashed), per-key rate limiting, Swagger UI docs at `/api/docs`. Planned endpoints: `GET /api/v1/artworks`, `GET /api/v1/artworks/:id`, `POST /api/v1/artworks`, `PUT /api/v1/artworks/:id`, `DELETE /api/v1/artworks/:id`, `GET /api/v1/galleries`.
- **B2. Real-time (WebSockets).** Socket.IO upgrades the basic chat from module 3 to live messaging, plus live online/offline presence, typing indicators and live notifications (new comment, friend request). Handles disconnect/reconnect cleanly and only sends events to the users concerned (per-user and per-conversation rooms).

## Project Structure

```
.
├── docker-compose.yml
├── nginx/                  # reverse proxy + TLS config
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── messages/               # en.json, ar.json, id.json
├── server.ts               # custom Node server: Next.js + Socket.IO
└── src/
    ├── app/
    │   ├── [locale]/       # pages (frontend team)
    │   │   ├── (auth)/     # login, register
    │   │   ├── u/[username]/
    │   │   ├── galleries/
    │   │   ├── artworks/
    │   │   ├── chat/
    │   │   ├── assistant/
    │   │   ├── privacy/
    │   │   └── terms/
    │   └── api/            # route handlers (backend team)
    │       ├── auth/
    │       ├── users/
    │       ├── galleries/
    │       ├── artworks/
    │       ├── files/
    │       ├── ai/
    │       └── v1/         # public API
    ├── components/         # shared UI
    ├── lib/
    │   ├── validation/     # Zod schemas, shared FE/BE
    │   ├── auth.ts
    │   └── prisma.ts
    └── server/             # backend services (business logic, sockets)
```

### Frontend / Backend boundary

Frontend and backend live in the same Next.js app but are kept as separate layers that only talk over HTTP, through a shared contract.

| Folder | Owner | Contains |
|---|---|---|
| `src/app/[locale]/`, `src/components/` | Frontend | Pages, layouts, UI components |
| `src/app/api/` | Backend | Route handlers: validate input → call a service → return JSON |
| `src/server/` | Backend | Business logic, Prisma, Socket.IO, OpenRouter calls |
| `src/lib/validation/` | Shared | Zod schemas, the API contract used by both sides |
| `prisma/` | Backend | Schema and migrations |

Rules:

1. Frontend code never imports from `src/server/` or Prisma; it only calls `/api/...`. Every file in `src/server/` starts with `import "server-only"`, so the build fails if a client component imports it.
2. No database access from pages, server components or server actions: everything goes through `/api` → `src/server/services`.
3. A feature starts with its Zod schema in `src/lib/validation/` and a stub route. The backend validates requests with it, the frontend uses it for forms and response types.
4. `CODEOWNERS` assigns reviews by folder, and `eslint-plugin-boundaries` fails the lint when the frontend imports backend code.

## Features List

*(to fill in as features are completed: feature, description, who worked on it)*

| Feature | Description | Member(s) |
|---|---|---|
| | | |

## Individual Contributions

*(to fill in at the end: what each member built, and the challenges they hit and how they solved them)*

### \<login1\>
### \<login2\>
### \<login3\>
### \<login4\>
### \<login5\>

## Resources

- [Next.js documentation](https://nextjs.org/docs)
- [React documentation](https://react.dev)
- [Prisma documentation](https://www.prisma.io/docs)
- [Auth.js documentation](https://authjs.dev)
- [next-intl documentation](https://next-intl.dev)
- [Tailwind CSS: logical properties / RTL](https://tailwindcss.com/docs)
- [Socket.IO documentation](https://socket.io/docs/v4/)
- [Vercel AI SDK](https://ai-sdk.dev)
- [OpenRouter documentation](https://openrouter.ai/docs)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [W3C: Structural markup and right-to-left text](https://www.w3.org/International/questions/qa-html-dir)

### AI usage

*(to fill in honestly as the project goes: which tools, for which tasks, which parts of the project.)* Planned so far: AI was used to help draft this README and the initial project plan. Any AI-generated code is reviewed by a teammate and must be fully understood by whoever commits it.

## Privacy Policy & Terms of Service

Available in the app at `/privacy` and `/terms`, linked from the footer on every page.
