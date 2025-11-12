# Control Panel UI - Architecture Analysis for Tasks List Feature

## Executive Summary

This document provides a comprehensive analysis of the control-panel-ui architecture to guide the implementation of a Tasks list feature. The codebase uses **SvelteKit 5** with reactive state management via `$state` and `$derived`, **Phoenix WebSocket** for real-time updates, **Tailwind CSS** for styling, and a clean separation between stores (state), API clients, and components.

---

## 1. Component Architecture & Patterns

### 1.1 Current List Components

#### Sessions List (`/src/routes/sessions/+page.svelte`)
**Location:** `/home/user/elixir/control-panel-ui/src/routes/sessions/+page.svelte`

The Sessions list is the primary list-based component. Key patterns:

```svelte
<script lang="ts">
  // State
  let filter = $state<FilterStatus>('all');
  let selectedSession = $state<string | null>(null);
  
  // Derived values (auto-update on dependency changes)
  const filteredSessions = $derived(
    filter === 'all'
      ? sessionsStore.sessions
      : sessionsStore.sessions.filter(s => s.status === filter)
  );
  
  // Lifecycle
  onMount(async () => {
    await sessionsStore.connect();
  });
  
  onDestroy(() => {
    sessionsStore.disconnect();
  });
</script>

<!-- Stats cards -->
<div class="grid grid-cols-4 gap-2">
  {#each stats...}
    <div class="bg-card/50 rounded-lg p-3 border border-border/30">
      <div class="text-xl font-bold">{value}</div>
    </div>
  {/each}
</div>

<!-- Filter buttons -->
<div class="flex gap-2 overflow-x-auto pb-2">
  {#each filters...}
    <button onclick={() => filter = ...}>
      {label}
    </button>
  {/each}
</div>

<!-- Loading/Error states -->
{#if isLoading}
  <div class="animate-spin">...</div>
{/if}

{#if error}
  <div class="bg-destructive/10 border border-destructive/50">
    {error}
  </div>
{/if}

<!-- List items with animations -->
{#each filteredSessions as session (session.id)}
  <div animate:flip={{ duration: 300 }} in:slide={{ duration: 200 }}>
    <!-- Item content -->
  </div>
{/each}

<!-- Empty state -->
{#if filteredSessions.length === 0}
  <div class="text-center py-12">
    <Icon icon="inbox" />
    <p>No results</p>
  </div>
{/if}

<!-- FAB (Floating Action Button) -->
<button class="fixed bottom-20 right-4 z-50">
  <Icon icon={isCreating ? "loader" : "plus"} />
</button>
```

**Key characteristics:**
- Status filtering system
- Real-time list updates via WebSocket
- Expandable item details
- Status badges and color coding
- Animations (flip, slide, fade transitions)
- Loading spinners and error states
- FAB for creating new items
- Telegram haptic feedback integration

### 1.2 Component Hierarchy

```
Layout (+layout.svelte)
├── BottomNav (navigation/BottomNav.svelte)
└── Page Routes
    ├── Dashboard (+page.svelte)
    ├── Sessions (sessions/+page.svelte)
    │   └── Modal components (inline)
    ├── Tasks (tasks/+page.svelte)
    │   ├── SessionSelector (tasks/SessionSelector.svelte)
    │   ├── CategorySelector (tasks/CategorySelector.svelte)
    │   └── DialogLinksAction (tasks/DialogLinksAction.svelte)
    ├── Analytics (analytics/+page.svelte)
    └── Settings (settings/+page.svelte)
```

### 1.3 Component Patterns Used

#### Modal Components
**SessionSelector (`/src/lib/components/tasks/SessionSelector.svelte`)**
```svelte
<!-- Backdrop + Modal pattern -->
{#if show}
  <!-- Backdrop -->
  <div class="fixed inset-0 bg-black/50 z-40" transition:fade></div>
  
  <!-- Modal -->
  <div class="fixed inset-x-4 top-1/2 ... z-50" transition:fly={{ y: 20 }}>
    <!-- Header with close button -->
    <!-- List content -->
    <!-- Info message -->
  </div>
{/if}
```

#### Shared Components
**Icon Component (`/src/lib/components/shared/Icon.svelte`)**
- Uses Iconify + Lucide icons
- Converts icon names to iconify format
- Props: `icon`, `class`, `width`, `height`

**MetricCard Component (`/src/lib/components/shared/MetricCard.svelte`)**
- Displays stats with title and value
- Used for dashboard metrics

#### Card Components (Shadcn-inspired)
Located in `/src/lib/components/ui/`:
- `card.svelte` - Base card container
- `card-header.svelte` - Card header
- `card-content.svelte` - Card content
- `card-title.svelte` - Card title

### 1.4 Composition Patterns

1. **State + UI Separation**
   - Stores handle state and logic
   - Components handle presentation only
   - Event handlers pass up to stores

2. **Derived Computations**
   - Use `$derived` for filtered/computed values
   - Automatically track dependencies
   - No manual subscriptions needed

3. **Modal Pattern**
   - Show/hide states managed by parent
   - Modal receives `show`, `onSelect`, `onClose` props
   - Backdrop click closes modal

4. **Inline Expandable Details**
   - Single selection state
   - Animated expand/collapse
   - Details in separate section

---

## 2. State Management

### 2.1 Store Organization

```
/src/lib/stores/
├── websocket.svelte.ts      # WebSocket connection management
├── sessions.svelte.ts        # Sessions data & lifecycle
├── tasks.svelte.ts          # Tasks data & operations
├── telegram.svelte.ts       # Telegram WebApp integration
└── mock-data.svelte.ts      # Mock data for testing
```

### 2.2 Sessions Store Pattern (`/src/lib/stores/sessions.svelte.ts`)

```typescript
export interface Session {
  id: string;
  request_id: string;
  status: 'pending' | 'creating' | 'active' | 'failed' | 'removed' | 'restarting';
  container_url?: string;
  telegram_user_id?: string;
  created_at?: string;
  failure_reason?: string;
  // UI-only fields
  username?: string;
  activity?: number;
  tasksCompleted?: number;
  tasksTotal?: number;
  recordsAdded?: number;
  lastActive?: Date;
}

class SessionsStore {
  // ===== REACTIVE STATE =====
  sessions = $state<Session[]>([]);
  availableSessions = $state<AvailableSession[]>([]);
  isLoading = $state(false);
  error = $state<string | null>(null);
  
  // ===== DERIVED VALUES (computed, auto-update) =====
  activeSessions = $derived(this.sessions.filter(s => s.status === 'active').length);
  pendingSessions = $derived(this.sessions.filter(s => s.status === 'pending' || s.status === 'creating').length);
  failedSessions = $derived(this.sessions.filter(s => s.status === 'failed').length);
  totalSessions = $derived(this.sessions.length);
  availableCount = $derived(this.availableSessions.length);
  
  // ===== PRIVATE STATE =====
  private userChannel: Channel | null = null;
  private readonly userId = 'admin';
  private readonly adminToken = 'dev_admin_token_change_in_production';
  
  // ===== LIFECYCLE METHODS =====
  async connect() {
    // Connect WebSocket with token
    // Join user channel
  }
  
  private joinUserChannel() {
    // Setup event listeners
    // Load initial data
  }
  
  private setupEventListeners() {
    this.userChannel?.on('session_created', (payload) => {...});
    this.userChannel?.on('session_failed', (payload) => {...});
    this.userChannel?.on('session_removed', (payload) => {...});
    // ... more events
  }
  
  // ===== ASYNC ACTIONS =====
  async loadSessions(): Promise<void> {
    // Fetch from server
  }
  
  async loadAvailableSessions(): Promise<void> {
    // Fetch available sessions
  }
  
  async createSession(): Promise<{ success: boolean; request_id?: string; error?: string }> {
    // Create and add to local state
  }
  
  async deleteSession(sessionId: string): Promise<{ success: boolean; error?: string }> {
    // Remove from server + local state
  }
  
  async restartSession(sessionId: string): Promise<{ success: boolean; error?: string }> {
    // Restart session
  }
  
  disconnect() {
    // Cleanup
  }
}

export const sessionsStore = new SessionsStore();
```

### 2.3 WebSocket Store Pattern (`/src/lib/stores/websocket.svelte.ts`)

```typescript
class WebSocketStore {
  private socket: Socket | null = $state(null);
  private channels: Map<string, Channel> = new Map();
  
  // Reactive state
  status = $state<ConnectionStatus>('disconnected');
  error = $state<string | null>(null);
  retryCount = $state(0);
  
  // Derived values
  isConnected = $derived(this.status === 'connected');
  isConnecting = $derived(this.status === 'connecting');
  
  // Methods
  connect(url: string, params?: Record<string, unknown>) { }
  disconnect() { }
  joinChannel(topic: string, params?: Record<string, unknown>): Channel | null { }
  leaveChannel(topic: string) { }
  getChannel(topic: string): Channel | undefined { }
  send(topic: string, event: string, payload: unknown = {}) { }
}

export const websocket = new WebSocketStore();
```

**Key patterns:**
- Exponential backoff for reconnection (1s, 2s, 5s, 10s, 30s)
- Connection state tracking
- Channel management with Map
- Error and status handling

### 2.4 Tasks Store Pattern (`/src/lib/stores/tasks.svelte.ts`)

```typescript
export interface TaskCategory {
  id: string;
  name: string;
  description: string;
  actions: TaskAction[];
}

export interface ParsingPreview {
  total_dialogs: number;
  total_links_new: number;
  new_links: DialogLink[];
  isLoading: boolean;
  error: string | null;
}

class TasksStore {
  categories: TaskCategory[] = [
    {
      id: 'parsing',
      name: 'Парсинг',
      description: '...',
      actions: [...]
    }
  ];
  
  parsingPreview = $state<ParsingPreview>({
    total_dialogs: 0,
    total_links_new: 0,
    new_links: [],
    isLoading: false,
    error: null
  });
  
  async loadParsingPreview(sessionId: string): Promise<{ success: boolean; error?: string }> {
    // Load preview data
  }
  
  async createSnowballTask(
    sessionId: string,
    linkCount: number,
    params: {...}
  ): Promise<{ success: boolean; error?: string }> {
    // Create task
  }
}

export const tasksStore = new TasksStore();
```

**Key patterns:**
- Static category definitions
- Mutable state for preview data
- Async methods with error handling
- Validation before operations

### 2.5 Reactive Patterns (Svelte 5)

```typescript
// State
let count = $state(0);

// Derived (computed)
let doubled = $derived(count * 2);

// Side effects
$effect(() => {
  console.log(`Count is ${count}`);
});

// Binding
let value = $bindable();

// Props with destructuring
let { title = $bindable(), count } = $props();
```

---

## 3. API Integration Patterns

### 3.1 API Client Structure

**Location:** `/src/lib/api/actions.ts`

```typescript
const API_BASE_URL = import.meta.env.VITE_BACKEND_URL || 'http://localhost:4000';

// ===== FUNCTION PATTERN =====
export async function scanDialogsPublic(
  sessionId: string,
  params?: { limit?: number; offset?: number }
): Promise<{ success: boolean; data?: ActionResponse; error?: string }> {
  try {
    const response = await fetch(`${API_BASE_URL}/api/v1/dialogs/scan_filtered/public`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        session_id: sessionId,
        params: {
          filter_type: 'public',
          ...params
        }
      })
    });
    
    if (!response.ok) {
      const error = await response.json();
      return {
        success: false,
        error: error.error || `HTTP ${response.status}`
      };
    }
    
    const data: ActionResponse = await response.json();
    return { success: true, data };
  } catch (error) {
    console.error('[API] scanDialogsPublic error:', error);
    return {
      success: false,
      error: error instanceof Error ? error.message : 'Network error'
    };
  }
}

// ===== POLLING PATTERN =====
export async function pollActionStatus(
  logId: string,
  options: {
    maxAttempts?: number;
    interval?: number;
    onProgress?: (attempt: number) => void;
  } = {}
): Promise<{ success: boolean; data?: ActionLog; error?: string }> {
  const { maxAttempts = 30, interval = 1000, onProgress } = options;
  
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    onProgress?.(attempt);
    
    const result = await getActionStatus(logId);
    
    if (!result.success) {
      return result;
    }
    
    if (result.data && ['executed', 'failed'].includes(result.data.status)) {
      return result;
    }
    
    await new Promise(resolve => setTimeout(resolve, interval));
  }
  
  return {
    success: false,
    error: 'Timeout: Action did not complete in time'
  };
}
```

**Response pattern:**
```typescript
{
  success: boolean;
  data?: T;
  error?: string;
}
```

### 3.2 API Response Types

**Location:** `/src/lib/types/actions.ts`

```typescript
export interface DialogLink {
  url: string;
  type: 'url' | 'mention';
  peer_title?: string;
  message_id?: number;
  date?: string;
}

export interface DialogsScanResult {
  ok: boolean;
  total_dialogs: number;
  total_links_found: number;
  total_links_new: number;
  total_urls_new: number;
  total_mentions_new: number;
  new_links: DialogLink[];
  processing_time_ms: number;
}

export interface ActionLog {
  log_id: string;
  session_id: string;
  action_name: string;
  params: Record<string, any>;
  status: 'queued' | 'executed' | 'failed';
  result?: DialogsScanResult | any;
  failure_reason?: string;
  created_at: string;
  executed_at?: string;
}

export interface ActionResponse {
  log_id: string;
  status: string;
  session_id: string;
  action_name: string;
  message: string;
}
```

### 3.3 Error Handling Pattern

1. **Try-catch for network errors**
2. **HTTP status checks**
3. **Consistent response format with `success` flag**
4. **Detailed error messages**

```typescript
const result = await someApiCall();
if (!result.success) {
  telegram.showAlert(`Error: ${result.error}`);
  return;
}
// Use result.data...
```

### 3.4 Loading State Management

```typescript
let isLoading = $state(false);
let error = $state<string | null>(null);

async function loadData() {
  isLoading = true;
  error = null;
  
  try {
    const result = await apiCall();
    if (!result.success) {
      error = result.error || 'Unknown error';
      return;
    }
    // Process data
  } catch (e) {
    error = e instanceof Error ? e.message : 'Unknown error';
  } finally {
    isLoading = false;
  }
}
```

---

## 4. WebSocket Real-time Updates

### 4.1 Phoenix Channel Architecture

**WebSocket Connection Flow:**

```
connect() 
  → WebSocket connects to server
  → Join user:admin channel
  → Setup event listeners
  → Load initial data
```

**Example - Sessions Store:**

```typescript
async connect() {
  if (!websocket.isConnected) {
    const wsUrl = import.meta.env.VITE_WS_URL || 'ws://localhost:4000/socket';
    websocket.connect(wsUrl, {
      token: this.adminToken
    });
    
    // Wait for connection
    await new Promise<void>((resolve) => {
      const checkConnection = setInterval(() => {
        if (websocket.isConnected) {
          clearInterval(checkConnection);
          resolve();
        }
      }, 100);
      
      setTimeout(() => {
        clearInterval(checkConnection);
        resolve();
      }, 5000);
    });
  }
  
  if (websocket.isConnected) {
    this.joinUserChannel();
  }
}

private joinUserChannel() {
  const topic = `user:${this.userId}`;
  this.userChannel = websocket.joinChannel(topic, { token: this.adminToken });
  
  if (!this.userChannel) {
    this.error = 'Failed to join user channel';
    return;
  }
  
  this.setupEventListeners();
  this.loadSessions();
  this.loadAvailableSessions();
}

private setupEventListeners() {
  if (!this.userChannel) return;
  
  this.userChannel.on('session_created', (payload: any) => {
    console.log('[Sessions] session_created:', payload);
    // Update local state
    const sessionIndex = this.sessions.findIndex(s => s.request_id === payload.request_id);
    if (sessionIndex !== -1) {
      this.sessions[sessionIndex] = {
        ...this.sessions[sessionIndex],
        status: 'active',
        container_url: payload.container_url,
        telegram_user_id: payload.telegram_user_id
      };
    }
  });
  
  this.userChannel.on('session_failed', (payload: any) => {
    // ... handle failure
  });
  
  this.userChannel.on('session_removed', (payload: any) => {
    this.sessions = this.sessions.filter(s => s.request_id !== payload.request_id);
  });
}
```

### 4.2 Channel Operations (Push/Receive)

```typescript
// Send request and wait for response
this.userChannel!
  .push('list_sessions', {})
  .receive('ok', (response: any) => {
    // Success
    this.sessions = response.sessions.map(...);
    this.isLoading = false;
  })
  .receive('error', (error: any) => {
    // Error
    this.error = 'Failed to load sessions';
    this.isLoading = false;
  })
  .receive('timeout', () => {
    // Timeout
    this.error = 'Request timeout';
    this.isLoading = false;
  });
```

### 4.3 Real-time Data Synchronization

**Pattern:**
1. Initial load via `push()` request
2. Listen for event broadcasts
3. Update local state on events
4. Components automatically re-render (via $derived)

**Example:**
```
User clicks "Create Session" → API call → 'request_session' event
→ Server broadcasts 'session_created' event
→ WebSocket listener updates sessions array
→ Component re-renders with new session (pending status)
→ Session moves through status: pending → creating → active
```

---

## 5. UI/UX Patterns

### 5.1 Loading States

#### Spinner Pattern
```svelte
{#if isLoading}
  <div class="flex flex-col items-center justify-center py-12" in:fade>
    <div class="w-12 h-12 border-4 border-primary/30 border-t-primary rounded-full animate-spin mb-4"></div>
    <p class="text-sm text-muted-foreground">Сканирование диалогов...</p>
  </div>
{/if}
```

#### Shimmer Skeleton (CSS-based)
```css
.shimmer {
  background: linear-gradient(
    90deg,
    hsl(var(--muted)) 0%,
    hsl(var(--muted-foreground) / 0.2) 50%,
    hsl(var(--muted)) 100%
  );
  background-size: 200% 100%;
  animation: shimmer 2s infinite;
}
```

#### Progress Bar
```svelte
<div class="h-1.5 bg-muted rounded-full overflow-hidden">
  <div 
    class="h-full bg-gradient-to-r from-primary to-primary/70 rounded-full animate-pulse" 
    style="width: {progress}%"
  />
</div>
```

### 5.2 Empty States

```svelte
<div class="text-center py-12" in:fade>
  <Icon icon="inbox" width="48" height="48" class="text-muted-foreground mb-2 mx-auto" />
  <p class="text-muted-foreground">Нет сессий с выбранным фильтром</p>
</div>
```

### 5.3 Error States

```svelte
{#if error}
  <div class="bg-destructive/10 border border-destructive/50 rounded-lg p-4" in:fade>
    <div class="flex items-start gap-3">
      <Icon icon="alert-circle" width="20" height="20" class="text-destructive flex-shrink-0 mt-0.5" />
      <div class="flex-1 min-w-0">
        <h3 class="font-medium text-destructive mb-1">Ошибка</h3>
        <p class="text-sm text-destructive/80">{error}</p>
      </div>
    </div>
  </div>
{/if}
```

### 5.4 Status Indicators & Badges

```svelte
<!-- Status Dot -->
<div class="w-3 h-3 rounded-full {STATUS_COLORS[session.status]} border-2 border-card"></div>

<!-- Status Badge -->
<span class="px-2 py-0.5 rounded-full text-[10px] font-medium {STATUS_COLORS[session.status]} text-white">
  {STATUS_TEXT[session.status]}
</span>

<!-- Status Mapping -->
const STATUS_COLORS: Record<SessionStatus, string> = {
  pending: 'bg-yellow-500',
  creating: 'bg-blue-500',
  active: 'bg-green-500',
  failed: 'bg-red-500',
  removed: 'bg-gray-500',
  restarting: 'bg-orange-500'
};
```

### 5.5 Card & List Item Layouts

**Card Structure (Sessions):**
```svelte
<div class="bg-card rounded-xl border border-border/50 overflow-hidden transition-all duration-300 hover:border-primary/50">
  <!-- Clickable header -->
  <button class="w-full p-4 text-left">
    <!-- Status indicator avatar -->
    <div class="w-10 h-10 rounded-full bg-muted flex items-center justify-center">
      <Icon icon="user" />
    </div>
    
    <!-- Title + Status -->
    <h3 class="font-semibold text-base">{title}</h3>
    <span class="px-2 py-0.5 rounded-full text-[10px] font-medium">{status}</span>
    
    <!-- Stats -->
    <div class="flex items-center gap-4 text-xs text-muted-foreground">
      <div class="flex items-center gap-1">
        <Icon icon="check-circle" />
        <span>{completed}/{total}</span>
      </div>
    </div>
  </button>
  
  <!-- Expanded details (conditional) -->
  {#if selectedId === item.id}
    <div class="px-4 pb-4 border-t border-border/50">
      <!-- Details grid -->
      <!-- Action buttons -->
    </div>
  {/if}
</div>
```

### 5.6 Animations & Transitions

```typescript
import { fade, slide, scale, flip } from 'svelte/transition';
import { cubicOut } from 'svelte/easing';

// Fade: Opacity change
<div in:fade={{ delay: 100, duration: 200 }}>...</div>

// Slide: Y-axis movement
<div in:slide={{ duration: 200 }}>...</div>

// Scale: Size change
<div in:scale={{ delay: 500, duration: 200 }}>...</div>

// Flip: Animate list reordering
<div animate:flip={{ duration: 300 }}>...</div>

// Custom easing
<div in:scale={{ duration: 300, easing: cubicOut }}>...</div>

// CSS animations
.animate-spin { animation: spin 1s linear infinite; }
.animate-pulse { animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite; }
```

### 5.7 Floating Action Button (FAB)

```svelte
<div class="fixed bottom-20 right-4 z-50">
  <div class="relative">
    <button
      onclick={handleAction}
      disabled={isDisabled}
      class="w-14 h-14 bg-primary hover:bg-primary/90 text-primary-foreground rounded-full shadow-lg flex items-center justify-center transition-all duration-200 active:scale-95 disabled:opacity-50 disabled:cursor-not-allowed"
      in:scale={{ delay: 500 }}
      aria-label="Create"
    >
      <Icon icon={isLoading ? "loader" : "plus"} width="24" height="24" class={isLoading ? "animate-spin" : ""} />
    </button>
    
    <!-- Badge with count -->
    {#if count > 0}
      <div class="absolute -bottom-1 -right-1 w-7 h-7 bg-success text-white rounded-full flex items-center justify-center text-xs font-bold shadow-lg border-2 border-background">
        {count}
      </div>
    {/if}
  </div>
</div>
```

---

## 6. Routing & Navigation

### 6.1 SvelteKit Routing Structure

```
/src/routes/
├── +layout.svelte           # Root layout (BottomNav)
├── +page.svelte            # Dashboard (/)
├── sessions/
│   └── +page.svelte        # Sessions list (/sessions)
├── tasks/
│   └── +page.svelte        # Tasks page (/tasks)
├── analytics/
│   └── +page.svelte        # Analytics (/analytics)
└── settings/
    └── +page.svelte        # Settings (/settings)
```

### 6.2 Navigation Implementation

**BottomNav Component:**
```svelte
<script lang="ts">
  import { page } from '$app/stores';
  import { goto } from '$app/navigation';
  
  const navItems = [
    { path: '/', icon: 'layout-dashboard', label: 'Dashboard' },
    { path: '/sessions', icon: 'users', label: 'Sessions' },
    { path: '/tasks', icon: 'list-todo', label: 'Tasks' },
    { path: '/analytics', icon: 'chart-line', label: 'Analytics' },
    { path: '/settings', icon: 'settings', label: 'Settings' }
  ];
  
  function handleNavClick(path: string) {
    telegram.impact('soft');
    telegram.select();
    goto(path);
  }
  
  $: currentPath = $page.url.pathname;
</script>

<nav class="fixed bottom-0 left-0 right-0 z-50 bg-card/95 backdrop-blur-xl border-t border-border">
  <div class="flex items-center justify-around h-16">
    {#each navItems as item}
      {@const isActive = currentPath === item.path}
      <button
        onclick={() => handleNavClick(item.path)}
        class:text-primary={isActive}
        class:text-muted-foreground={!isActive}
      >
        {#if isActive}
          <div class="absolute -top-0.5 left-1/2 -translate-x-1/2 w-8 h-0.5 bg-primary rounded-full" />
        {/if}
        <Icon icon={item.icon} width="24" height="24" />
        <span class="text-[10px] font-medium">{item.label}</span>
      </button>
    {/each}
  </div>
</nav>
```

### 6.3 Page Lifecycle

```svelte
<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  
  onMount(async () => {
    // Connect to store
    await sessionsStore.connect();
    
    // Load initial data
    // Setup listeners
  });
  
  onDestroy(() => {
    // Cleanup
    sessionsStore.disconnect();
  });
</script>

<svelte:head>
  <title>Page Title - Control Panel</title>
</svelte:head>

<!-- Content -->
```

---

## 7. Styling System

### 7.1 CSS Framework & Theme

**Tailwind CSS + Custom CSS Variables**

```css
/* /src/app.css */
:root {
  /* Color palette */
  --background: 216 28% 7%;           /* Dark background */
  --foreground: 213 31% 91%;          /* Light text */
  --card: 217 33% 10%;               /* Card background */
  
  /* Semantic colors */
  --primary: 207 89% 54%;            /* Telegram blue */
  --primary-foreground: 0 0% 100%;
  
  --secondary: 215 28% 17%;
  --secondary-foreground: 213 31% 91%;
  
  --destructive: 0 72% 51%;          /* Red */
  --destructive-foreground: 0 0% 100%;
  
  --success: 142 76% 36%;            /* Green */
  --success-foreground: 0 0% 100%;
  
  --warning: 38 92% 50%;             /* Orange */
  --warning-foreground: 0 0% 100%;
  
  --muted: 215 28% 17%;
  --muted-foreground: 217 19% 54%;
  
  --border: 215 28% 17%;
  --input: 215 28% 17%;
  --ring: 207 89% 54%;
  
  --radius: 0.75rem;                 /* Border radius */
}

/* Telegram safe area */
.telegram-safe-area-top {
  padding-top: env(safe-area-inset-top);
}

.telegram-safe-area-bottom {
  padding-bottom: calc(env(safe-area-inset-bottom) + 60px);
}

/* Shimmer animation */
.shimmer {
  background: linear-gradient(90deg, ...);
  background-size: 200% 100%;
  animation: shimmer 2s infinite;
}
```

### 7.2 Component Styling Patterns

**Using Tailwind with conditional classes:**
```svelte
<button
  class="px-4 py-2 rounded-lg font-medium transition-all duration-200"
  class:bg-primary={isActive}
  class:text-primary-foreground={isActive}
  class:bg-secondary={!isActive}
  class:text-secondary-foreground={!isActive}
>
  {label}
</button>
```

**Using Tailwind opacity modifiers:**
```svelte
<div class="bg-card/50">...</div>         <!-- 50% opacity -->
<div class="border border-border/50">...</div>  <!-- 50% opacity border -->
<div class="hover:bg-primary/90">...</div>      <!-- Hover state -->
<div class="bg-destructive/10">...</div>        <!-- Light background -->
```

**Color system:**
- `bg-primary` / `text-primary` - Main action color (Telegram blue)
- `bg-secondary` / `text-secondary` - Secondary elements
- `bg-destructive` / `text-destructive` - Danger/error states
- `bg-success` / `text-success` - Success states
- `bg-warning` / `text-warning` - Warning/pending states
- `bg-muted` / `text-muted` - Disabled/secondary text
- `border` / `border-border` - Borders

### 7.3 Responsive Design

**Mobile-first approach:**
```svelte
<div class="grid grid-cols-2 gap-3">...</div>    <!-- 2 columns -->
<div class="grid grid-cols-4 gap-2">...</div>    <!-- 4 columns for stats -->
<div class="flex flex-col gap-2">...</div>       <!-- Stack on mobile -->
<div class="flex flex-col md:flex-row gap-2">...</div>  <!-- Row on desktop -->
```

**Safe areas for notch/safe regions:**
```svelte
<div class="telegram-safe-area-top">...</div>
<div class="telegram-safe-area-bottom">...</div>
```

---

## 8. TypeScript Types

### 8.1 Type Definitions Structure

```
/src/lib/types/
├── actions.ts      # API action types
├── app.ts          # App domain types
└── websocket.ts    # WebSocket types
```

### 8.2 App Types (`/src/lib/types/app.ts`)

```typescript
export type SessionStatus = 'active' | 'paused' | 'error' | 'idle';
export type TaskStatus = 'queue' | 'inProgress' | 'completed' | 'failed';
export type TaskPriority = 'low' | 'medium' | 'high';

export interface Session {
  id: string;
  username: string;
  status: SessionStatus;
  activity: number;
  tasksCompleted: number;
  tasksTotal: number;
  recordsAdded: number;
  lastActive: Date;
  avatarUrl?: string;
}

export interface Task {
  id: string;
  title: string;
  description: string;
  status: TaskStatus;
  priority: TaskPriority;
  sessions: number;
  progress: number;
  total: number;
  createdAt: Date;
}

export interface MetricCard {
  title: string;
  value: string | number;
  change?: string;
  icon: string;
  trend?: 'up' | 'down' | 'neutral';
}

export interface ActivityEvent {
  id: string;
  type: 'success' | 'info' | 'warning' | 'error';
  message: string;
  timestamp: Date;
  sessionId?: string;
}
```

### 8.3 Action Types (`/src/lib/types/actions.ts`)

```typescript
export interface DialogLink {
  url: string;
  type: 'url' | 'mention';
  peer_title?: string;
  message_id?: number;
  date?: string;
}

export interface DialogsScanResult {
  ok: boolean;
  total_dialogs: number;
  total_links_found: number;
  total_links_new: number;
  new_links: DialogLink[];
  processing_time_ms: number;
}

export interface ActionLog {
  log_id: string;
  session_id: string;
  action_name: string;
  params: Record<string, any>;
  status: 'queued' | 'executed' | 'failed';
  result?: DialogsScanResult | any;
  failure_reason?: string;
  created_at: string;
  executed_at?: string;
}

export interface ActionResponse {
  log_id: string;
  status: string;
  session_id: string;
  action_name: string;
  message: string;
}
```

---

## 9. Detailed Pattern Examples

### 9.1 Complete Sessions Page Flow

**1. Page Component Structure:**
```svelte
<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import { sessionsStore } from '$lib/stores/sessions.svelte';
  import { telegram } from '$lib/stores/telegram.svelte';
  
  let filter = $state<FilterStatus>('all');
  let selectedSession = $state<string | null>(null);
  let isCreating = $state(false);
  
  const filteredSessions = $derived(
    filter === 'all'
      ? sessionsStore.sessions
      : sessionsStore.sessions.filter(s => s.status === filter)
  );
  
  onMount(async () => {
    await sessionsStore.connect();
  });
  
  onDestroy(() => {
    sessionsStore.disconnect();
  });
  
  async function handleCreateSession() {
    if (isCreating) return;
    isCreating = true;
    
    const result = await sessionsStore.createSession();
    if (result.success) {
      telegram.notify('success');
    } else {
      telegram.showAlert(`Error: ${result.error}`);
    }
    
    isCreating = false;
  }
</script>

<!-- Stats -->
<!-- Filters -->
<!-- Loading/Error/Empty states -->
<!-- List with items -->
<!-- FAB -->
```

**2. Store Pattern:**
- Connect on mount
- Listen to WebSocket events
- Update local state on events
- Disconnect on unmount

**3. Component renders:**
- Stats derived from store
- Filtered list derived from store
- Each item is memoized with `(session.id)` key
- Animations on state changes

### 9.2 Tasks Modal Flow

**1. Parent (Tasks Page):**
```svelte
let showSessionSelector = $state(false);
let showCategorySelector = $state(false);
let showDialogLinksAction = $state(false);
let selectedSession = $state<Session | null>(null);

function handleCreateTask() {
  showSessionSelector = true;
}

function handleSelectSession(session: Session) {
  selectedSession = session;
  showSessionSelector = false;
  showCategorySelector = true;
}

async function handleSelectCategory(categoryId: string) {
  showCategorySelector = false;
  if (categoryId === 'parsing' && selectedSession) {
    showDialogLinksAction = true;
    await tasksStore.loadParsingPreview(selectedSession.request_id);
  }
}
```

**2. Modal Components (SessionSelector):**
```svelte
{#if show}
  <!-- Backdrop with fade -->
  <!-- Modal with fly -->
  <!-- List of active sessions -->
  <!-- Empty state if no sessions -->
{/if}
```

**3. Dialog Action Component:**
```svelte
<!-- Loading state: spinner -->
<!-- Error state: alert box -->
<!-- Success state: stats + form -->
<!-- Action buttons -->
```

### 9.3 Real-time Update Flow

**Scenario: Creating a Session**

1. User clicks FAB
2. Component calls `sessionsStore.createSession()`
3. Store sends `request_session` push to WebSocket
4. Server creates session with 'pending' status
5. Server broadcasts `session_created` event
6. WebSocket listener receives event
7. Store updates `sessions` array
8. Component detects change (via $derived)
9. List re-renders with new item (pending status)
10. User sees progress bar for pending/creating status
11. When session becomes active:
    - Server broadcasts `session_created` (again with active status)
    - Store updates session.status to 'active'
    - Component shows stats instead of progress bar

---

## 10. Best Practices Observed

### 10.1 State Management Best Practices

1. **Single source of truth** - Data lives in stores, not components
2. **Derived values** - Use `$derived` instead of computed properties
3. **Reactive updates** - Components automatically react to store changes
4. **Type safety** - All store data is typed
5. **Isolation** - Stores are independent, can be tested separately

### 10.2 API Integration Best Practices

1. **Consistent response format** - `{ success, data?, error? }`
2. **Error messages** - User-friendly error messages
3. **Loading states** - Always show loading, error, and empty states
4. **Cancellation** - No cancellation logic yet, but could be added
5. **Polling with limits** - Polling has maxAttempts to prevent infinite loops

### 10.3 Component Best Practices

1. **Composition over inheritance** - Small, focused components
2. **Props validation** - Props are typed
3. **Event handling** - Events bubble up to parent components
4. **Cleanup** - onDestroy handlers cleanup resources
5. **Accessibility** - aria-labels, semantic HTML, keyboard navigation

### 10.4 UI/UX Best Practices

1. **Loading states** - Always provide feedback (spinner, progress bar)
2. **Error states** - Clear error messages with icons
3. **Empty states** - Don't just show nothing, provide context
4. **Animations** - Smooth transitions (fade, slide, scale)
5. **Haptic feedback** - Telegram haptic feedback for interactions
6. **Status indicators** - Color-coded status badges
7. **Responsive design** - Mobile-first, respects safe areas

### 10.5 Code Organization Best Practices

1. **Feature directories** - Related files grouped together
2. **Index files** - Export from index.ts (though simple here)
3. **Type definitions** - Separate from implementations
4. **Utility functions** - Shared helpers in utils/
5. **Documentation** - Comments on complex logic

---

## 11. Recommendations for Tasks List Implementation

### 11.1 Architecture Approach

Follow the **Sessions list pattern** since it's most mature:

```
/src/lib/stores/tasks-list.svelte.ts
├── tasks: Task[]              # Main list
├── isLoading: boolean
├── error: string | null
├── selectedTaskId: string | null (for expand/collapse)
├── filter: TaskStatus          # queue, inProgress, completed, failed
├── sortBy: 'date' | 'priority' | 'status'
├── $derived filteredTasks
├── $derived taskStats (by status)
├── connect()                   # WebSocket setup
├── loadTasks()                 # Fetch from API
├── getTaskStatus(taskId)       # Poll or push
├── cancelTask(taskId)          # Cancel operation
├── deleteTask(taskId)          # Delete task
└── disconnect()                # Cleanup
```

### 11.2 Component Structure

```svelte
<!-- /src/routes/tasks-list/+page.svelte -->
<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import { tasksListStore } from '$lib/stores/tasks-list.svelte';
  import TaskListItem from '$lib/components/tasks-list/TaskListItem.svelte';
  
  let filter = $state<TaskStatus>('queue');
  
  const filteredTasks = $derived(
    filter === 'all'
      ? tasksListStore.tasks
      : tasksListStore.tasks.filter(t => t.status === filter)
  );
  
  onMount(async () => {
    await tasksListStore.connect();
  });
  
  onDestroy(() => {
    tasksListStore.disconnect();
  });
</script>

<!-- Stats cards -->
<!-- Filter buttons -->
<!-- Loading/Error/Empty states -->
<!-- Task list -->
<!-- Task detail modals -->
```

### 11.3 Task Item Component

```svelte
<!-- /src/lib/components/tasks-list/TaskListItem.svelte -->
<script lang="ts">
  import type { Task } from '$lib/stores/tasks-list.svelte';
  
  interface Props {
    task: Task;
    isSelected?: boolean;
    onSelect?: (taskId: string) => void;
    onCancel?: (taskId: string) => void;
    onDelete?: (taskId: string) => void;
  }
  
  let { task, isSelected = false, onSelect, onCancel, onDelete } = $props();
</script>

<!-- Status badge -->
<!-- Priority indicator -->
<!-- Progress bar -->
<!-- Session count -->
<!-- Created date -->
<!-- Action buttons -->
```

### 11.4 Type Definitions

```typescript
// /src/lib/types/tasks.ts
export type TaskStatus = 'queue' | 'inProgress' | 'completed' | 'failed';
export type TaskPriority = 'low' | 'medium' | 'high';

export interface Task {
  id: string;
  name: string;
  description?: string;
  status: TaskStatus;
  priority: TaskPriority;
  sessionIds: string[];      // Which sessions run this task
  progress: number;          // 0-100
  total?: number;            // Total items to process
  createdAt: Date;
  updatedAt: Date;
  completedAt?: Date;
  failureReason?: string;
}

export interface TaskStats {
  queued: number;
  inProgress: number;
  completed: number;
  failed: number;
  total: number;
}
```

### 11.5 WebSocket Integration

```typescript
// In tasksListStore
private setupEventListeners() {
  this.userChannel?.on('task_queued', (payload) => {
    this.tasks.push(payload.task);
  });
  
  this.userChannel?.on('task_started', (payload) => {
    const index = this.tasks.findIndex(t => t.id === payload.task_id);
    if (index !== -1) {
      this.tasks[index].status = 'inProgress';
    }
  });
  
  this.userChannel?.on('task_progress', (payload) => {
    const index = this.tasks.findIndex(t => t.id === payload.task_id);
    if (index !== -1) {
      this.tasks[index].progress = payload.progress;
    }
  });
  
  this.userChannel?.on('task_completed', (payload) => {
    const index = this.tasks.findIndex(t => t.id === payload.task_id);
    if (index !== -1) {
      this.tasks[index].status = 'completed';
      this.tasks[index].completedAt = new Date();
    }
  });
  
  this.userChannel?.on('task_failed', (payload) => {
    const index = this.tasks.findIndex(t => t.id === payload.task_id);
    if (index !== -1) {
      this.tasks[index].status = 'failed';
      this.tasks[index].failureReason = payload.reason;
    }
  });
}
```

### 11.6 UI Components Strategy

```
TaskListPage
├── Stats Cards (by status)
├── Filter/Sort Controls
├── Loading/Error/Empty States
├── Task List
│   └── TaskListItem (repeating)
│       ├── Status badge
│       ├── Priority indicator
│       ├── Progress bar
│       ├── Session list
│       └── Actions (cancel, delete, expand)
├── TaskDetailsModal (when selected)
└── TaskActionsModal (cancel confirmation)
```

### 11.7 API Endpoints Expected

```typescript
// Push operations
userChannel.push('list_tasks', { filter?, sort? })
userChannel.push('get_task', { task_id })
userChannel.push('cancel_task', { task_id })
userChannel.push('delete_task', { task_id })

// Events from server
userChannel.on('task_queued', (task) => {})
userChannel.on('task_started', (payload) => {})
userChannel.on('task_progress', (payload) => {})
userChannel.on('task_completed', (task) => {})
userChannel.on('task_failed', (payload) => {})
```

---

## 12. File Summary

### Key Files Reference

**Stores:**
- `/src/lib/stores/sessions.svelte.ts` - Sessions management (REFERENCE PATTERN)
- `/src/lib/stores/tasks.svelte.ts` - Tasks actions
- `/src/lib/stores/websocket.svelte.ts` - WebSocket connection
- `/src/lib/stores/telegram.svelte.ts` - Telegram WebApp integration

**Pages:**
- `/src/routes/sessions/+page.svelte` - Sessions list (REFERENCE IMPLEMENTATION)
- `/src/routes/tasks/+page.svelte` - Tasks creation flow
- `/src/routes/+page.svelte` - Dashboard

**Components:**
- `/src/lib/components/tasks/SessionSelector.svelte` - Modal pattern
- `/src/lib/components/tasks/CategorySelector.svelte` - Modal pattern
- `/src/lib/components/tasks/DialogLinksAction.svelte` - Complex form
- `/src/lib/components/shared/Icon.svelte` - Icon wrapper
- `/src/lib/components/navigation/BottomNav.svelte` - Navigation

**Types:**
- `/src/lib/types/app.ts` - App domain types
- `/src/lib/types/actions.ts` - API types
- `/src/lib/types/websocket.ts` - WebSocket types

**API:**
- `/src/lib/api/actions.ts` - API client

**Utilities:**
- `/src/lib/utils/helpers.ts` - Color/status mappings
- `/src/lib/utils/cn.ts` - Class name utilities

**Styling:**
- `/src/app.css` - Theme and globals
- `/tailwind.config.js` - Tailwind configuration

---

## 13. Implementation Checklist

When implementing Tasks list feature:

- [ ] Create `/src/lib/stores/tasks-list.svelte.ts` following sessions pattern
- [ ] Define types in `/src/lib/types/tasks.ts`
- [ ] Create API functions in `/src/lib/api/tasks.ts`
- [ ] Create `/src/routes/tasks-list/+page.svelte` (main page)
- [ ] Create `/src/lib/components/tasks-list/TaskListItem.svelte`
- [ ] Create `/src/lib/components/tasks-list/TaskDetailsModal.svelte`
- [ ] Create `/src/lib/components/tasks-list/TaskCancelModal.svelte`
- [ ] Add WebSocket event listeners in tasksListStore
- [ ] Update navigation to include tasks-list route
- [ ] Test WebSocket event flow
- [ ] Test loading/error/empty states
- [ ] Test filtering and sorting
- [ ] Test animations and transitions
- [ ] Ensure responsive design on mobile
- [ ] Add Telegram haptic feedback
- [ ] Performance testing (large lists)

---

## Conclusion

The control-panel-ui follows a clean, well-organized architecture with:

1. **Reactive state management** using Svelte 5 runes (`$state`, `$derived`)
2. **Real-time WebSocket integration** via Phoenix channels
3. **Type-safe API integration** with consistent error handling
4. **Beautiful UI patterns** with Tailwind CSS and smooth animations
5. **Mobile-first design** with Telegram safe areas and haptic feedback
6. **Clear separation of concerns** (stores, API, components)

The **Sessions list** is the best reference implementation for creating the Tasks list feature, as it demonstrates all patterns used in the codebase.

