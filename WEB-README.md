# Qitae Content Management Dashboard

A professional content management system built with React, Express, and PostgreSQL. Features role-based access control, sector filtering, and an editorial workflow system.

## 🚀 Quick Start

### Prerequisites
- Node.js 20+
- PostgreSQL 15+

### Installation & Running

```bash
# Install dependencies
npm install

# Set up database (creates tables and schema)
npm run db:push

# Start development server on default port 5000
npm run dev

# Or run on a specific port (e.g., 3000)
PORT=3000 npm run dev
```

The application will be available at **http://localhost:3000** when using the PORT environment variable, or **http://localhost:5000** by default.

### Database Reset

To clear all data and reset the database to initial state:

```bash
# Run the reset script
npx tsx script/reset-db.ts

# Then re-push the schema
npm run db:push
```

### Demo Users

Login with any of these credentials (username is the key, no password required for demo):

| User | Username | Role | Assigned Sectors |
|------|----------|------|------------------|
| Alex Admin | alex | Admin | Technology, Finance |
| Jamie Editor | jamie | Editor | Technology, Health |
| Sam Reviewer | sam | Reviewer | Finance, Health |

---

## 📁 Folder Structure

```
.
├── client/                    # React frontend (Vite)
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/           # Reusable shadcn UI components
│   │   │   ├── content-filters.tsx    # Filter bar component
│   │   │   └── layout-shell.tsx       # Main layout wrapper
│   │   ├── pages/
│   │   │   ├── login.tsx     # Login page
│   │   │   ├── dashboard.tsx # Content list & filters
│   │   │   ├── create-content.tsx     # Create new content
│   │   │   └── content-detail.tsx     # View & edit content
│   │   ├── hooks/
│   │   │   ├── use-auth.tsx  # Authentication context & mutations
│   │   │   └── use-content.ts        # Content API queries & mutations
│   │   ├── lib/
│   │   │   ├── queryClient.ts        # React Query client setup
│   │   │   └── utils.ts              # Helper utilities
│   │   ├── App.tsx           # Main app component with routing
│   │   └── main.tsx          # Entry point
│   └── index.html
│
├── server/                    # Express backend
│   ├── index.ts              # Server entry point
│   ├── routes.ts             # API routes & route handlers
│   ├── storage.ts            # Database access layer
│   ├── db.ts                 # Drizzle ORM client
│   └── auth.test.ts          # Authentication tests
│
├── shared/                    # Shared code
│   ├── schema.ts             # Database schema & enums
│   └── routes.ts             # API route definitions (RPC-style)
│
├── script/
│   └── build.ts              # Production build script
│
├── vite.config.ts            # Vite configuration
├── tailwind.config.ts        # Tailwind CSS configuration
├── tsconfig.json             # TypeScript configuration
├── package.json              # Dependencies
└── drizzle.config.ts         # Drizzle ORM configuration
```

---

## 🔐 Role + Sector Access Control

### Architecture

Access control is enforced at **two levels**:

1. **Backend (Server)**: All API endpoints validate role + sector permissions
2. **Frontend (Client)**: UI elements are conditionally rendered based on user permissions

### Implementation

#### Backend Enforcement (`server/routes.ts`)

```typescript
// Middleware for role-based access
const requireRole = (roles: string[]) => (req, res, next) => {
  if (!roles.includes(req.user.role)) {
    return res.status(403).json({ message: "Forbidden" });
  }
  next();
};

// Sector validation on content endpoints
if (user.role !== ROLES.ADMIN && !user.assignedSectors.includes(item.sector)) {
  return res.status(403).json({ message: "Access denied to this content" });
}
```

#### Frontend Enforcement (`client/src/hooks/use-auth.tsx`)

The `useAuth()` hook provides the current user and their permissions. Components check permissions before rendering:

```typescript
// Example: Only show "Create" button for Editors and Admins
{(user.role === ROLES.EDITOR || user.role === ROLES.ADMIN) && (
  <Link href="/create">Create Content</Link>
)}
```

### Roles & Permissions

| Role | Create | Edit Draft | Submit | Approve | View All | View Assigned |
|------|--------|-----------|--------|---------|----------|----------------|
| **Admin** | ✅ | ✅ | ✅ | ✅ | ✅ (All sectors) | ✅ |
| **Editor** | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ (Assigned only) |
| **Reviewer** | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ (Assigned only) |

### Sector-Based Filtering

- **Admins**: See content from ALL sectors
- **Editors & Reviewers**: See only content from their assigned sectors

**Implementation**:
- Backend filters: If a user requests content, only accessible sectors are returned
- Frontend filters: When listing content, UI shows filters only for assigned sectors
- Security: Backend validates that users cannot request sectors they don't have access to

```typescript
// server/routes.ts - Strict sector filtering
if (req.query.sector) {
  const requestedSector = String(req.query.sector);
  if (user.role !== ROLES.ADMIN && !user.assignedSectors.includes(requestedSector)) {
    return res.status(403).json({ message: "Access to this sector denied" });
  }
}
```

---

## 🔄 Workflow State Machine

The content workflow follows a strict state machine with the following states and transitions:

### States

- **Draft** - Initial state, editable by creator/admin
- **In Review** - Submitted for approval, read-only to creator
- **Published** - Approved by reviewer, read-only to everyone

### State Transitions

```
Draft ─────────────────────── In Review ──────────────── Published
  ↑          (Editor Submit)      ↑      (Reviewer Approve)
  │                              │
  └──────────────────────────────┘
        (Admin Edit Anytime)
```

### Transition Rules

| From | To | Allowed Roles | Condition |
|------|-----|---------------|-----------|
| Draft → In Review | Editor, Admin | Must be Draft |
| In Review → Published | Reviewer, Admin | Must be In Review |
| In Review → Draft | Admin only | Admin override |
| Any → Any | Admin | No restrictions |

**Implementation** (`server/routes.ts`):

```typescript
app.post(api.content.workflow.submit.path, requireAuth, async (req, res) => {
  // 1. Must be Draft
  // 2. Must be Editor or Admin
  // 3. Must have sector access
  // 4. Create audit log with "submitted" action
});

app.post(api.content.workflow.approve.path, requireAuth, async (req, res) => {
  // 1. Must be In Review
  // 2. Must be Reviewer or Admin
  // 3. Must have sector access
  // 4. Create audit log with "approved" action
});
```

---

## 📊 Audit Trail

All content modifications are logged in the `audit_logs` table:

```typescript
export const auditLogs = pgTable("audit_logs", {
  id: serial("id").primaryKey(),
  contentId: integer("content_id").notNull(),
  action: text("action").notNull(), // "created", "updated", "submitted", "approved"
  performedById: integer("performed_by_id").notNull(),
  performedAt: timestamp("performed_at").defaultNow().notNull(),
  details: text("details"),
});
```

**Displayed in**: Content detail view shows full audit trail with timestamps and user names.

---

## 🎯 Architecture & Design Decisions

### Tech Stack

| Layer | Technology | Reason |
|-------|-----------|--------|
| **Frontend** | React 18 + TypeScript | Type safety, component reusability |
| **Backend** | Express + TypeScript | Lightweight, fast, easy to scale |
| **Database** | PostgreSQL + Drizzle | Relational data, type-safe ORM |
| **Styling** | Tailwind CSS | Utility-first, responsive by default |
| **HTTP Client** | React Query | Automatic caching, refetching, sync |
| **UI Components** | shadcn/ui | Pre-built, accessible, customizable |
| **Routing** | Wouter | Lightweight, Vite-optimized |
| **Auth** | Passport.js + Session | Standard, session-based auth |

### Key Architectural Decisions

#### 1. **Shared Schema (Type Safety)**

Both frontend and backend share the same `shared/schema.ts` with Zod schemas. This eliminates type mismatches:

```typescript
// shared/schema.ts
export const insertContentSchema = createInsertSchema(content).omit({
  id: true,
  createdAt: true,
  updatedAt: true,
  createdById: true,
});

// Used in both server and client
const validatedData = insertContentSchema.parse(input);
```

**Benefit**: Single source of truth for data shape. Changes propagate automatically to frontend.

#### 2. **RPC-Style API Routes**

Instead of REST `/content` endpoint, use a structured route definition object:

```typescript
// shared/routes.ts
export const api = {
  content: {
    list: { method: 'GET', path: '/api/content', input: z.object(...) },
    get: { method: 'GET', path: '/api/content/:id', responses: {...} },
    create: { method: 'POST', path: '/api/content', input: z.object(...) },
  }
}

// Used in frontend with full type inference
const res = await fetch(api.content.list.path);
```

**Benefit**: Type-safe API calls, single definition for validation & docs.

#### 3. **Session-Based Authentication**

Using Passport.js with in-memory session store (for MVP):

```typescript
app.use(session({ store: new SessionStore() }));
passport.use(new LocalStrategy(...));
```

**Why not JWT?**
- Session is simpler for server-side rendering & CSRF protection
- Backend controls logout (revoke session immediately)
- Good enough for internal dashboards

**Production note**: Replace `MemoryStore` with Redis.

#### 4. **Client-Side Access Control + Backend Validation**

UI only shows buttons users can click, but **backend ALWAYS validates**:

```typescript
// Frontend: Conditionally render button
{user.role === ROLES.EDITOR && <button>Submit</button>}

// Backend: Always validate
if (user.role !== ROLES.EDITOR) return res.status(403).json({...})
```

**Benefit**: Defense in depth. Frontend UX is helpful; backend prevents exploitation.

#### 5. **Single Database for Auth + Data**

All user sessions and content stored in PostgreSQL. No separate cache layer initially:

```typescript
// Authentication
session { secret, store: PostgreSQL }

// Content
users, content, auditLogs tables
```

**Tradeoff**: Simpler architecture vs. lower session lookup performance. Good for <1000 concurrent users.

---

## 🔄 Offline Queue (Future Enhancement)

**Current Status**: Not yet implemented, but architecture supports it.

### Proposed Implementation

When network is offline, queue actions in IndexedDB:

```typescript
// client/src/lib/offlineQueue.ts (Not yet implemented)

interface QueuedAction {
  id: string;
  type: 'create' | 'update' | 'submit' | 'approve';
  contentId?: number;
  payload: any;
  timestamp: number;
}

export class OfflineQueue {
  async add(action: QueuedAction) {
    // Store in IndexedDB
  }
  
  async sync() {
    // Retry all queued actions when online
  }
}
```

### Integration Points

1. **useContent hook**: Wrap mutations to catch offline errors
2. **Service Worker**: Detect online/offline status
3. **React Query**: Use `onMutate` to update UI optimistically

### Challenges Addressed

- **Conflict resolution**: If user edits same content on another device, last-write-wins
- **Order guarantee**: Queue preserves action order (submit before approve)
- **Partial failures**: If sync fails, user is notified and can retry manually

---

## ⚖️ Tradeoffs

### 1. **In-Memory Sessions vs. Persistent Store**

| Aspect | Choice | Tradeoff |
|--------|--------|----------|
| Session Store | MemoryStore | Lose sessions on server restart (MVP ok) |
| Overhead | ~1KB per session | Low memory for <100 concurrent users |
| Production | Switch to Redis | +Complexity, +Latency (but reliable) |

### 2. **Password-less "Demo" Auth**

**Choice**: Users login with username only, no password required.

**Why**: This is a content dashboard, not a security-critical system. For MVP, reduces friction.

**Trade**: 
- ✅ Fast development, easy testing
- ❌ No actual authentication (only for demo)
- 🔧 Production: Add bcrypt hashing + password complexity rules

```typescript
// Current: Allows any password
if (user.password !== password) return done(null, false);

// Production: Should hash & compare
if (!bcrypt.compareSync(password, user.hashedPassword)) return done(null, false);
```

### 3. **Frontend-First Validation vs. Backend Duplication**

**Choice**: Zod schemas are shared (`shared/schema.ts`). No duplication.

**Benefit**: Single source of truth, changes auto-propagate.

**Risk**: If a bug in schema exists, it affects both layers. Mitigation: Comprehensive tests.

### 4. **Sector Filtering: Backend Filter vs. In-Memory Filter**

**Choice**: Backend applies sector filter with SQL `WHERE`, frontend re-filters for safety.

```typescript
// Backend: Filter in SQL
if (filters?.sector) conditions.push(eq(content.sector, filters.sector));

// Frontend: Re-filter in case of staleness
if (user.role !== ROLES.ADMIN) {
  content = content.filter(c => user.assignedSectors.includes(c.sector));
}
```

**Why**: Defense in depth. Backend prevents data leakage; frontend is safety net.

**Downside**: Slight redundancy, but clarity > performance for this scale.

### 5. **Drizzle ORM vs. Raw SQL**

**Choice**: Drizzle with type-safe queries.

```typescript
// Type-safe, prevents SQL injection
await db.select().from(content)
  .where(eq(content.id, id));
```

**Tradeoff**:
- ✅ Type safety, IDE autocomplete
- ✅ Prevents SQL injection
- ❌ Learning curve (vs. raw SQL)
- ❌ ~1-2ms overhead per query (negligible)

---

## 🚀 Deployment

### Build for Production

```bash
npm run build
```

Outputs:
- `dist/index.cjs` - Server bundle (ESbuild)
- `dist/public/` - Client bundle (Vite)

### Run in Production

```bash
npm run start
```

Sets `NODE_ENV=production`, uses pre-built bundles, serves client from static files.

### Environment Variables

```bash
PORT=5000                          # Server port
SESSION_SECRET=<random-key>        # Session encryption key
DATABASE_URL=postgresql://user...  # PostgreSQL connection
NODE_ENV=production                # Runtime mode
```

---

## 📈 What Would I Improve Next

### Priority 1: **Security**

1. **Password Hashing**: Implement bcrypt for real auth
2. **HTTPS**: Enforce TLS in production
3. **CSRF Protection**: Add CSRF tokens to form submissions
4. **Rate Limiting**: Prevent brute force attacks on login
5. **SQL Injection Prevention**: Audit all queries (Drizzle helps, but verify)

### Priority 2: **Performance**

1. **Caching**: Add Redis for session store & content cache
2. **Database Indexing**: Index `(sector, status)` for faster filters
3. **Lazy Loading**: Code-split components by route
4. **Image Optimization**: Compress Qitae logo and other assets
5. **Pagination**: Implement cursor-based pagination for large content lists

### Priority 3: **Features**

1. **Offline Support**: Implement service worker + IndexedDB queue
2. **Search**: Full-text search on content title/body
3. **Bulk Actions**: Select multiple items to approve/archive
4. **Comments/Feedback**: Allow reviewers to leave inline comments
5. **Content Versioning**: Track all versions of a document

### Priority 4: **Observability**

1. **Logging**: Structured logs (Winston/Pino) sent to aggregator
2. **Error Tracking**: Sentry for frontend + backend error monitoring
3. **Metrics**: Prometheus metrics for request latency, error rates
4. **Audit Trail Export**: Download audit logs as CSV/PDF
5. **User Analytics**: Track which sectors users access most

### Priority 5: **Testing**

1. **Unit Tests**: Jest for utilities, hooks, components
2. **Integration Tests**: Vitest for API routes
3. **E2E Tests**: Playwright for full user flows (login → create → submit → approve)
4. **Accessibility Tests**: axe-core for a11y compliance
5. **Performance Tests**: Lighthouse CI for budget alerts

### Priority 6: **Infrastructure**

1. **Docker**: Containerize for deployment
2. **CI/CD**: GitHub Actions for automated tests + deployment
3. **Database Backups**: Automated daily backups to S3
4. **Monitoring**: Uptime monitoring + alerts
5. **Multi-Region**: Replicate database to multiple regions

### Priority 7: **Product**

1. **Mobile App**: React Native version using shared schema
2. **Notifications**: Email/SMS alerts for content approvals
3. **Integrations**: Webhooks to notify external systems
4. **Multi-Language**: i18n for Spanish, French, etc.
5. **Custom Workflows**: Allow admins to define custom approval steps

---

## 🧪 Testing

### Run Tests

```bash
# Unit tests
npm test

# Integration tests (auth, routes)
npm run test:server

# E2E tests (coming soon)
npm run test:e2e
```

### Test Coverage

Current tests cover:
- ✅ Authentication flow (login, logout, me)
- ✅ Workflow transitions (draft → in review → published)
- ⚠️ Role-based access (partial)
- ⚠️ Sector filtering (partial)

---

## 📝 API Documentation

### Authentication

```
POST /api/auth/login
Body: { username: string }
Response: User { id, name, role, assignedSectors }

POST /api/auth/logout
Response: { message: "Logged out" }

GET /api/auth/me
Response: User | null
```

### Content

```
GET /api/content?sector=Technology&status=Draft&sortBy=updatedAt
Response: Content[]

GET /api/content/:id
Response: Content & { creator, updater, auditLogs[] }

POST /api/content
Body: { title, body, sector }
Response: Content

PUT /api/content/:id
Body: { title, body, sector }
Response: Content (only if Draft)

POST /api/content/:id/workflow/submit
Response: Content & { auditLogs: [..., { action: "submitted" }] }

POST /api/content/:id/workflow/approve
Response: Content & { auditLogs: [..., { action: "approved" }] }
```

---

## 🤝 Contributing

1. Create a branch: `git checkout -b feature/my-feature`
2. Make changes and commit: `git commit -m "Add my feature"`
3. Push and create a pull request
4. Ensure tests pass: `npm test`

---

## 📄 License

MIT

---

## 👥 Support

For questions or issues, please open a GitHub issue or contact the maintainers.
