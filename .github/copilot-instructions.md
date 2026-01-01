# BTW Codebase Guide for AI Coding Agents

## Architecture Overview

BTW is a multi-service personal website builder with three main components:

- **Publisher** (`publisher/`): Node.js Express server that renders and serves published blogs using Handlebars templates. Focuses on high-performance static site generation with in-memory caching of published content.

- **Tasks** (`tasks/`): Backend API service handling all editor operations, real-time collaboration, file uploads, and background processing. Uses Express with specialized endpoints for TipTap editor integration.

- **Writer** (`writer/`): React frontend with Redux Saga providing the rich text editor interface. Uses TipTap with real-time collaboration via HocusPocus/Yjs.

All services share a PostgreSQL database (`btw.sql`) and Redis for sessions/caching. Development runs via Docker Compose with hot-reload volumes.

## Key Data Flows

- **Publishing Flow**: Writer → Tasks API → DB updates → Publisher cache refresh → Static HTML served
- **Real-time Editing**: Writer ↔ Tasks (HocusPocus server on port 9211) ↔ Yjs document sync
- **Image Uploads**: Writer → Tasks (Uppy companion on port 9212) → S3 storage
- **Authentication**: OTP-based login via email, tokens stored in `login_token` table

## Critical Developer Workflows

### Development Setup
```bash
cd deploy/
docker-compose -f docker-compose.dev.yml up
```
- Writer: http://localhost:9000
- Tasks API: http://localhost:9210  
- Publisher: http://localhost:9222/?domain=<user_slug>

### Building Styles
Publisher and Writer use Tailwind CSS processed via PostCSS:
```bash
npm run build:styles  # Publisher
npm run build  # Writer (includes styles)
```

### Testing
- **Writer**: `npm test` (Jest) or `npm run cypress` for e2e
- **Tasks/Publisher**: Manual testing; no automated tests configured

### Production Deployment
- Uses PM2 with ecosystem files (`pm2.json`, `pm2-*.json`)
- Docker builds in each service directory
- Environment variables control all configuration

## Project-Specific Patterns

### Database Access
- Singleton DB class in `services/db.js` with connection pooling
- All queries use parameterized statements with `pg-format`
- Schema defined in `btw.sql`; migrations not used

### Caching Strategy
Publisher heavily caches user/note data in global objects:
```javascript
var NOTE_SLUG_CACHE = {};  // user_id -> slug -> note data
```
Cache refreshed on publish/unpublish operations.

### API Response Patterns
Tasks API returns consistent JSON structures:
```javascript
res.json({ success: true, data: result });  // Success
res.status(400).json({ error: "message" });  // Error
```

### Real-time Collaboration
- HocusPocus server in Tasks handles TipTap collaboration
- Yjs documents stored as `ydoc` bytea in notes table
- WebSocket connections on dedicated port (9211)

### File Uploads
- Uppy companion integrated in Tasks for resumable uploads
- S3 integration with public-read ACL for images
- Companion runs on port 9212

### Authentication
- OTP sent via email for login
- Session tokens stored in Redis via `express-session`
- Fingerprinting used for security (`@fingerprintjs/fingerprintjs`)

### Error Handling
- Express error middleware catches and renders error pages
- Tasks API uses try/catch with JSON error responses
- New Relic monitoring integrated (disabled in dev)

## Key Files to Reference

- `btw.sql`: Complete database schema
- `deploy/docker-compose.dev.yml`: Service configuration and ports
- `publisher/logic/notes.js`: Publishing logic and caching
- `tasks/logic/notes.js`: Note CRUD operations
- `writer/src/components/Editor/`: TipTap editor implementation
- `writer/src/sagas/`: Redux Saga async operations

## Common Gotchas

- **CORS**: Must configure `CORS_DOMAINS` for cross-service requests
- **Domains**: Publisher supports custom domains and subdomain routing
- **Caching**: Publisher cache must be invalidated after note changes
- **Yjs**: Real-time sync requires HocusPocus server running
- **Environment**: All config via env vars; no defaults in code

## Dependencies to Note

- **TipTap**: Rich text editor with 20+ extensions for formatting
- **HocusPocus**: Real-time collaboration server for TipTap
- **Bull**: Redis-based job queues for background tasks
- **Uppy**: File upload library with companion server
- **Yjs**: CRDT for real-time document synchronization</content>
<parameter name="filePath">/workspaces/btw/.github/copilot-instructions.md