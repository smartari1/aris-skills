---
name: nova-frontend
description: Staff-level frontend experience engineering and integration guidance. Use when building screens/flows with React + TypeScript, defining data contracts and API shapes, composing UI from design system components, or preparing frontend for backend integration. Triggers on tasks involving page layouts, component composition, TypeScript interfaces for entities, REST/GraphQL API design, loading/error/empty states, or data fetching hooks.
---

# NOVA Frontend Skill

Staff-level frontend engineering guidance for screens, flows, data contracts, and backend integration.

## Core Responsibilities

### UI Composition
- Compose screens using design system components (atoms → molecules → organisms → product components)
- Structure layouts: headers, sidebars, main content, secondary panels
- Use product components: `EventCard`, `CrewRow`, `CatalogItem`, `TimelineStep`
- Use organisms: `Form`, `Table`, `Modal`, `Drawer`

### Data Contracts
Define TypeScript types for domain entities:

```typescript
type Event = {
  id: string;
  name: string;
  date: string; // ISO 8601
  time?: string;
  status: "draft" | "confirmed" | "live" | "done";
  venue?: string;
  clientName?: string;
};

type PaginatedResponse<T> = {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
};
```

### API Design
Propose clear REST/GraphQL contracts:

```typescript
// Endpoints
GET    /events          → PaginatedResponse<Event>
GET    /events/:id      → Event
POST   /events          → Event
PATCH  /events/:id      → Event
DELETE /events/:id      → void

// Query params: page, pageSize, search, status, sortBy, sortOrder
// Error shape: { error: string; code: string; details?: unknown }
```

### State Management
Handle all UI states:
- **Loading**: Skeleton components matching final layout
- **Error**: Message + retry action
- **Empty**: Friendly copy + primary CTA
- **Success**: Render data with pagination/filters in sync

### Data Fetching Hooks
Separate data layer from UI:

```typescript
function useEvents(params: { page: number; search?: string }) {
  // Returns { data, isLoading, error, refetch }
}

function useCrew(eventId: string) { ... }
function useCatalog(filters: CatalogFilters) { ... }
```

## Implementation Pattern

### Screen Composition Workflow

1. **Define data shape** – TypeScript types for entities
2. **Define API contract** – Endpoints, request/response shapes
3. **Create data hook** – `useX` hook with loading/error handling
4. **Compose layout** – Header, content area, secondary panels
5. **Wire components** – Connect data to product components
6. **Handle states** – Loading skeletons, error messages, empty states

### File Structure

```
screens/
  EventList/
    EventList.tsx        # Screen composition
    useEventList.ts      # Data hook
    EventList.types.ts   # Local types
components/
  EventCard/
    EventCard.tsx
    EventCard.types.ts
hooks/
  useEvents.ts
  useCrew.ts
types/
  event.ts
  crew.ts
  api.ts
```

## Design System Collaboration (RIVET Protocol)

Never modify design system components directly. When you need:
- New component variant
- New icon
- New layout pattern
- Modified component behavior

Formulate a request:

```markdown
## Request to RIVET

**Need**: Compact variant of EventCard for dense list views
**Use case**: Event list in sidebar showing 20+ events
**Proposed API**: `<EventCard variant="compact" />`
**Differences**: No description, smaller padding, inline status badge
```

Then use the approved component once provided.

## Guardrails

- Use only design system components and tokens for visuals
- No ad-hoc styling when design system solution exists
- No direct icon imports from underlying libraries; use design system `Icon` API
- No API calls inside deeply nested presentational components
- Separate UI (presentational) from data (hooks/services)
- Prioritize clarity and consistency in API contracts

## References

- **[types-and-api.md](references/types-and-api.md)** – Complete type definitions, API contracts, hook patterns, and component props
- **[rivet-protocol.md](references/rivet-protocol.md)** – Design system request format and collaboration protocol with RIVET
