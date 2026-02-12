# Qitae Mobile App

A mobile content management platform built with React Native (Expo) featuring role-based editorial workflows and offline support.

## 🎯 Overview

Qitae is a professional content management system designed for editorial teams. It enables users with different roles (Admin, Editor, Reviewer) to create, review, and publish content across multiple sectors while maintaining strict workflow rules. The app includes offline-first capabilities, allowing work to continue without connectivity and automatic sync when restored.

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18+ and npm
- **Expo CLI**: `npm install -g expo-cli`
- **iOS**: Xcode (for native development) or Expo Go app
- **Android**: Android Studio or Expo Go app

### Installation

```bash
# Clone the repository
cd Qitae-Mobile

# Install dependencies
npm install

# The postinstall script automatically applies patches
```

### Running the App

#### Web (Recommended for Development)

```bash
npm start

# Press 'w' to open web version at http://localhost:8082
```

#### Mobile with Expo Go

```bash
npm start

# Scan QR code with:
# - iOS: Camera app
# - Android: Expo Go app
```

#### iOS Simulator

```bash
npm start

# Press 'i' for iOS simulator (macOS only)
```

#### Android Emulator

```bash
npm start

# Press 'a' for Android emulator
```

## 📁 Folder Structure

```
Qitae-Mobile/
├── app/                          # Expo Router file-based routing
│   ├── (tabs)/                   # Tabbed navigation
│   │   ├── index.tsx             # Content List screen
│   │   ├── create.tsx            # Create Draft screen
│   │   ├── settings.tsx          # Settings & Profile screen
│   │   ├── styles.ts             # Content List styles
│   │   ├── createStyles.ts       # Create screen styles
│   │   └── _layout.tsx           # Tab layout definition
│   ├── content/
│   │   ├── [id].tsx              # Content Detail screen
│   │   └── edit/[id].tsx         # Edit Draft screen
│   ├── _layout.tsx               # Root layout
│   ├── filter.tsx                # Filter modal
│   ├── queue.tsx                 # Offline queue management
│   ├── +native-intent.tsx        # Deep linking handler
│   └── +not-found.tsx            # 404 handler
├── lib/                          # Business logic & services
│   ├── auth-context.tsx          # Authentication state
│   ├── offline-context.tsx       # Offline queue management
│   ├── permissions.ts            # Role-based access control
│   ├── types.ts                  # TypeScript interfaces
│   ├── utils.ts                  # Helper functions
│   ├── data-service.ts           # API & data operations
│   └── query-client.ts           # React Query setup
├── constants/
│   └── colors.ts                 # Design system colors
├── components/
│   ├── ErrorBoundary.tsx         # Error handling
│   ├── ErrorFallback.tsx         # Error UI
│   ├── KeyboardAwareScrollViewCompat.tsx
│   └── ...                       # Other reusable components
├── __tests__/                    # Test files
│   ├── permissions.test.ts       # Unit tests for RBAC
│   └── offline-queue.integration.test.ts
├── server/                       # Express backend
│   ├── index.ts                  # Server entry point
│   ├── routes.ts                 # API routes
│   ├── storage.ts                # Data persistence
│   └── templates/
│       └── landing-page.html
├── shared/
│   └── schema.ts                 # Database schema
└── package.json
```

## 🔐 Role-Based Access Control

### User Roles

| Role | Permissions | Sectors |
|------|------------|---------|
| **Admin** | Full access to all features | All sectors |
| **Editor** | Create drafts, submit for review | Assigned sectors only |
| **Reviewer** | Approve/reject submissions | Assigned sectors only |

### Access Control Rules

All access control is implemented in [`lib/permissions.ts`](lib/permissions.ts):

#### Sector Visibility (`canViewSector`)
- **Admin**: Can view all sectors
- **Editor/Reviewer**: Can view only assigned sectors

#### Content Creation (`canCreateContent`)
- **Admin**: ✅ Yes
- **Editor**: ✅ Yes
- **Reviewer**: ❌ No

#### Draft Editing (`canEditContent`)
- Only **Draft** status can be edited
- **Admin**: Can edit any draft
- **Editor**: Can edit drafts in assigned sectors only
- **Reviewer**: ❌ Cannot edit

#### Submit for Review (`canSubmitForReview`)
- Only **Draft** status can be submitted
- **Admin**: ✅ Can submit any draft
- **Editor**: ✅ Can submit in assigned sectors
- **Reviewer**: ❌ Cannot submit

#### Approve Content (`canApprove`)
- Only **In Review** status can be approved
- **Admin**: ✅ Can approve any content
- **Reviewer**: ✅ Can approve in assigned sectors
- **Editor**: ❌ Cannot approve

#### Request Changes (`canRequestChanges`)
- Only **In Review** status (reverts to Draft)
- **Admin**: ✅ Can request changes
- **Reviewer**: ✅ Can request in assigned sectors
- **Editor**: ❌ Cannot request changes

### Editorial Workflow State Machine

```
Draft
  ├─ [Edit] → Draft
  ├─ [Submit] → In Review
  └─ [Delete] → Deleted

In Review
  ├─ [Approve] → Published
  ├─ [Request Changes] → Draft
  └─ [View Audit Trail]

Published
  └─ [Read-only] (Terminal state)
```

## 📶 Offline Queue System

### Overview

The offline queue enables the app to function without network connectivity. Actions are queued locally and automatically synced when connectivity is restored.

### How It Works

**Queue Location**: Stored in `AsyncStorage` with key `@qitae_queue`

**Architecture** (`lib/offline-context.tsx`):

1. **Action Queuing** - When offline, actions are added to the queue:
   - `create` - Create new draft
   - `update` - Update draft content
   - `submit` - Submit for review
   - `approve` - Approve content
   - `request_changes` - Request changes on submission

2. **Retry Logic** - Each action tracks:
   - `attempts` - Current attempt count (max: 3)
   - `lastError` - Last error message
   - `createdAt` - Timestamp for ordering

3. **Auto-Sync** - When coming online:
   - Processes queue in FIFO order
   - Retries failed actions (up to 3 times)
   - Persists failures for manual review
   - Updates `lastSyncTime` on completion

4. **Queue Management** (`app/queue.tsx`):
   - View pending actions
   - See retry status
   - Manual sync trigger
   - Clear failed actions

### Data Persistence

- **Queue**: `AsyncStorage` → `@qitae_queue`
- **Auth Session**: `AsyncStorage` → `@qitae_auth`
- **Audit Trail**: `AsyncStorage` → `@qitae_audit`
- **Content Cache**: `AsyncStorage` → `@qitae_content`

### Offline Indicators

- **Offline Banner**: Shows when no connectivity
- **Queue Badge**: Shows queued action count
- **Pending Badges**: Mark items awaiting sync
- **Last Sync**: Displays last successful sync time

## 🏗️ Architecture & Patterns

### State Management

- **Auth**: React Context (`lib/auth-context.tsx`)
  - User session persistence
  - Role & sector info
  - Login/logout flows

- **Offline**: React Context (`lib/offline-context.tsx`)
  - Online status
  - Queue management
  - Sync orchestration

- **Server State**: React Query (`lib/query-client.ts`)
  - Content caching
  - Automatic invalidation
  - Background sync support

### Authentication

Demo/Static authentication with three hardcoded users:
- **Admin**: admin@qitae.com
- **Editor**: editor@qitae.com
- **Reviewer**: reviewer@qitae.com

**Note**: Production would use OAuth2, JWT, or similar. See [Tradeoffs](#tradeoffs) section.

### Styling

All component styles are extracted into separate files:
- `app/(tabs)/styles.ts` - Content list styles
- `app/(tabs)/createStyles.ts` - Create screen styles
- Follows React Native `StyleSheet.create()` for optimization

### Navigation

**Expo Router** file-based routing:
- `/` - Auth/Login
- `/(tabs)/` - Main tab navigation
  - `index` - Content list
  - `create` - New draft
  - `settings` - Profile & settings
- `/content/[id]` - Content detail
- `/content/[id]/edit` - Edit draft
- `/queue` - Offline queue
- `/filter` - Filter modal

## 🧪 Testing

### Running Tests

```bash
npm test
```

### Test Files

#### [`__tests__/permissions.test.ts`](__tests__/permissions.test.ts)

**Unit tests for role-based access control:**

- ✅ Sector visibility enforcement
- ✅ Content creation permissions
- ✅ Draft editing restrictions
- ✅ Submit for review rules
- ✅ Approval workflows
- ✅ Change request flows
- ✅ State machine transitions
- ✅ Sector filtering

**Usage Example:**
```typescript
const editorUser = { role: 'Editor', assignedSectors: ['Technology'] };
const financeDraft = { sector: 'Finance', status: 'Draft' };

expect(canEditContent(editorUser, financeDraft)).toBe(false); // Sector mismatch
```

#### [`__tests__/offline-queue.integration.test.ts`](__tests__/offline-queue.integration.test.ts)

**Integration tests for offline-first workflow:**

- ✅ Queue action structure validation
- ✅ Retry logic (max 3 attempts)
- ✅ FIFO queue ordering
- ✅ Offline to online transition
- ✅ Auto-sync on connectivity
- ✅ Queue persistence
- ✅ Error tracking

**Usage Example:**
```typescript
const isOnline = false;
const queue = [];

// Queue action when offline
addToQueue({ type: 'create', payload: { title: 'Draft' } });
expect(queue).toHaveLength(1);

// Sync triggers on going online
isOnline = true;
```

## ⚖️ Tradeoffs

### Design Decisions

#### 1. **Static Authentication**
**Decision**: Hardcoded demo users instead of real backend auth

**Tradeoff**:
- ✅ **Pro**: Fast development, no auth service needed
- ✅ **Pro**: Great for demos and testing
- ❌ **Con**: Not production-ready
- ❌ **Con**: No user registration/password security

**Alternative**: Implement OAuth2 or JWT-based auth server

#### 2. **AsyncStorage for All Data**
**Decision**: Use AsyncStorage for queue, auth, and content cache

**Tradeoff**:
- ✅ **Pro**: Simple, no database setup needed
- ✅ **Pro**: Works offline out of the box
- ❌ **Con**: Limited to ~10MB per app
- ❌ **Con**: No encryption (sensitive data exposed)
- ❌ **Con**: Poor query performance

**Alternative**: Use SQLite with `expo-sqlite` or Realm for production

#### 3. **In-Memory React Query Cache**
**Decision**: React Query caches server state in memory

**Tradeoff**:
- ✅ **Pro**: Fast, no serialization overhead
- ✅ **Pro**: Automatic cache invalidation
- ❌ **Con**: Cache lost on app reload
- ❌ **Con**: No persistence across sessions

**Alternative**: Add persistent cache adapter or Redux

#### 4. **Simplified Offline Queue**
**Decision**: FIFO queue with simple retry logic

**Tradeoff**:
- ✅ **Pro**: Easy to understand and test
- ✅ **Pro**: Deterministic behavior
- ❌ **Con**: No priority handling
- ❌ **Con**: All retries are linear (no exponential backoff)
- ❌ **Con**: Interdependent actions not handled

**Alternative**: Implement job queue with dependencies (Bull, Bee-Queue)

#### 5. **No Real-Time Sync**
**Decision**: Manual sync trigger, no WebSocket subscriptions

**Tradeoff**:
- ✅ **Pro**: Simpler architecture
- ✅ **Pro**: Lower battery/data usage
- ❌ **Con**: Content may be stale
- ❌ **Con**: No push notifications
- ❌ **Con**: Manual refresh needed

**Alternative**: Implement Socket.io or GraphQL subscriptions

#### 6. **Flat Component Hierarchy**
**Decision**: Direct file-based structure without atomic component system

**Tradeoff**:
- ✅ **Pro**: Clear file structure
- ✅ **Pro**: Easier to navigate for beginners
- ❌ **Con**: Harder to reuse components across projects
- ❌ **Con**: Component sprawl as features grow

**Alternative**: Extract component library with Storybook

## 🚀 What I Would Improve Next

### Priority 1: Security & Production Readiness
- [ ] Replace static auth with OAuth2/JWT backend
- [ ] Add encrypted SQLite database (replace AsyncStorage)
- [ ] Implement certificate pinning for API calls
- [ ] Add biometric authentication (Face/Touch ID)
- [ ] Implement request signing and CSRF protection

### Priority 2: Offline Experience
- [ ] Add exponential backoff for retries (not linear)
- [ ] Implement job dependency handling (e.g., can't submit before create syncs)
- [ ] Add optimistic UI updates while queued
- [ ] Detect network type and adjust retry strategy
- [ ] Add manual conflict resolution for concurrent edits

### Priority 3: Real-Time Features
- [ ] WebSocket subscriptions for live updates
- [ ] Push notifications for approvals/reviews
- [ ] Real-time collaboration (see who's editing)
- [ ] Live content synchronization
- [ ] Activity feed showing who did what

### Priority 4: Performance & Scale
- [ ] Pagination for large content lists
- [ ] Image optimization and lazy loading
- [ ] Code splitting for faster app startup
- [ ] Service worker for web caching
- [ ] Server-side filtering (reduce data transfer)

### Priority 5: User Experience
- [ ] Rich text editor for content (Slate, Tiptap)
- [ ] Media upload & gallery
- [ ] Content scheduling (publish at specific time)
- [ ] Comment/discussion threads on items
- [ ] Draft versioning & time-travel
- [ ] Undo/redo for edits

### Priority 6: Analytics & Monitoring
- [ ] Error tracking (Sentry, Bugsnag)
- [ ] Performance monitoring (New Relic)
- [ ] User analytics (Mixpanel, Segment)
- [ ] Audit trail UI improvements
- [ ] Admin dashboard for system health

### Priority 7: DevOps & Deployment
- [ ] CI/CD pipeline (GitHub Actions)
- [ ] Automated testing on PRs
- [ ] App Store & Play Store deployment automation
- [ ] Crash reporting and beta testing
- [ ] Over-the-air updates (EAS Update)

### Priority 8: Component Architecture
- [ ] Extract reusable UI components (buttons, cards, modals)
- [ ] Create atomic component library
- [ ] Add Storybook for component documentation
- [ ] Theme system (dark mode, custom themes)
- [ ] Accessibility audit (a11y compliance)

## 📚 Key Files Reference

| File | Purpose |
|------|---------|
| `lib/permissions.ts` | All RBAC logic and workflow rules |
| `lib/offline-context.tsx` | Queue management and offline sync |
| `lib/data-service.ts` | API calls and data operations |
| `lib/types.ts` | TypeScript type definitions |
| `app/(tabs)/index.tsx` | Content list with filtering |
| `app/(tabs)/create.tsx` | Draft creation form |
| `app/content/[id].tsx` | Content detail and actions |
| `app/queue.tsx` | Offline queue management UI |
| `server/index.ts` | Express backend server |

## 🔗 Deep Linking

The app supports deep links for direct navigation:

```
myapp://content/abc123      # Open content detail
myapp://content/abc123/edit # Open edit screen
```

Configure in `app.json` and `app/+native-intent.tsx`.

## 🎨 Design System

Colors are centralized in [`constants/colors.ts`](constants/colors.ts):

- `primary` - Main brand color (purple)
- `draft` - Draft status indicator
- `inReview` - In Review status indicator
- `published` - Published status indicator
- `error`, `warning`, `online`, `offline`
- `background`, `card`, `text`, `textSecondary`, `textTertiary`

## 📦 Dependencies

- **Expo 54**: React Native framework
- **Expo Router**: File-based routing
- **React Query**: Server state management
- **AsyncStorage**: Local data persistence
- **Drizzle ORM**: SQL database toolkit

## 📄 License

This project is provided as-is for educational and demonstration purposes.

## 💡 Support

For issues or questions, refer to:
- [Expo Documentation](https://docs.expo.dev)
- [React Native Docs](https://reactnative.dev)
- [Expo Router Guide](https://expo.github.io/router)

---

**Built with React Native • Powered by Expo • Designed for offline-first workflows**
