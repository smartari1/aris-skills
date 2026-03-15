# Type Definitions & API Patterns Reference

Reference for domain entity types, API contracts, and implementation patterns.

## Table of Contents
- [Domain Entity Types](#domain-entity-types)
- [API Response Patterns](#api-response-patterns)
- [Hook Patterns](#hook-patterns)
- [Component Props Patterns](#component-props-patterns)

## Domain Entity Types

### Event

```typescript
type EventStatus = "draft" | "confirmed" | "live" | "done" | "cancelled";

type Event = {
  id: string;
  name: string;
  description?: string;
  date: string;           // ISO 8601 date
  startTime?: string;     // HH:mm format
  endTime?: string;       // HH:mm format
  status: EventStatus;
  venue?: Venue;
  venueId?: string;
  client?: Client;
  clientId?: string;
  crew?: CrewAssignment[];
  catalog?: CatalogAssignment[];
  notes?: string;
  createdAt: string;
  updatedAt: string;
};

type EventSummary = Pick<Event, "id" | "name" | "date" | "status" | "venue">;
```

### Crew

```typescript
type CrewRole = "lead" | "support" | "specialist" | "vendor";

type CrewMember = {
  id: string;
  firstName: string;
  lastName: string;
  email: string;
  phone?: string;
  role: CrewRole;
  skills: string[];
  availability: AvailabilityStatus;
  avatarUrl?: string;
  createdAt: string;
  updatedAt: string;
};

type CrewAssignment = {
  id: string;
  eventId: string;
  crewMemberId: string;
  crewMember: CrewMember;
  role: string;
  confirmedAt?: string;
};

type AvailabilityStatus = "available" | "tentative" | "unavailable";
```

### Catalog

```typescript
type CatalogCategory = "equipment" | "supplies" | "rental" | "service";

type CatalogItem = {
  id: string;
  name: string;
  description?: string;
  category: CatalogCategory;
  sku?: string;
  unitPrice: number;
  currency: string;
  quantity: number;
  imageUrl?: string;
  tags: string[];
  createdAt: string;
  updatedAt: string;
};

type CatalogAssignment = {
  id: string;
  eventId: string;
  catalogItemId: string;
  catalogItem: CatalogItem;
  quantity: number;
  unitPrice: number;
  notes?: string;
};
```

### Timeline

```typescript
type TimelineStepStatus = "pending" | "in_progress" | "completed" | "skipped";

type TimelineStep = {
  id: string;
  eventId: string;
  title: string;
  description?: string;
  scheduledAt: string;
  completedAt?: string;
  status: TimelineStepStatus;
  assigneeId?: string;
  assignee?: CrewMember;
  order: number;
};
```

### Supporting Types

```typescript
type Venue = {
  id: string;
  name: string;
  address: string;
  city: string;
  capacity?: number;
  contactName?: string;
  contactEmail?: string;
  contactPhone?: string;
};

type Client = {
  id: string;
  name: string;
  email: string;
  phone?: string;
  company?: string;
};
```

## API Response Patterns

### Pagination

```typescript
type PaginatedResponse<T> = {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
  hasNextPage: boolean;
  hasPrevPage: boolean;
};

type PaginationParams = {
  page?: number;      // default: 1
  pageSize?: number;  // default: 20, max: 100
};
```

### Filtering & Sorting

```typescript
type SortOrder = "asc" | "desc";

type EventFilters = {
  search?: string;
  status?: EventStatus | EventStatus[];
  dateFrom?: string;
  dateTo?: string;
  venueId?: string;
  clientId?: string;
};

type EventSortField = "name" | "date" | "status" | "createdAt" | "updatedAt";

type EventListParams = PaginationParams & EventFilters & {
  sortBy?: EventSortField;
  sortOrder?: SortOrder;
};
```

### Error Responses

```typescript
type ApiError = {
  error: string;
  code: string;
  details?: Record<string, string[]>;
  timestamp: string;
  path: string;
};

// Common error codes
// - VALIDATION_ERROR: Invalid input data
// - NOT_FOUND: Resource not found
// - UNAUTHORIZED: Authentication required
// - FORBIDDEN: Permission denied
// - CONFLICT: Resource conflict (duplicate, etc.)
// - INTERNAL_ERROR: Server error
```

### API Endpoints

```typescript
// Events
GET    /api/events                    → PaginatedResponse<EventSummary>
GET    /api/events/:id                → Event
POST   /api/events                    → Event
PATCH  /api/events/:id                → Event
DELETE /api/events/:id                → void

// Crew
GET    /api/crew                      → PaginatedResponse<CrewMember>
GET    /api/crew/:id                  → CrewMember
GET    /api/events/:eventId/crew      → CrewAssignment[]
POST   /api/events/:eventId/crew      → CrewAssignment
DELETE /api/events/:eventId/crew/:id  → void

// Catalog
GET    /api/catalog                   → PaginatedResponse<CatalogItem>
GET    /api/catalog/:id               → CatalogItem
GET    /api/events/:eventId/catalog   → CatalogAssignment[]
POST   /api/events/:eventId/catalog   → CatalogAssignment

// Timeline
GET    /api/events/:eventId/timeline  → TimelineStep[]
POST   /api/events/:eventId/timeline  → TimelineStep
PATCH  /api/timeline/:id              → TimelineStep
```

## Hook Patterns

### Basic Data Hook

```typescript
type UseQueryResult<T> = {
  data: T | undefined;
  isLoading: boolean;
  isError: boolean;
  error: ApiError | null;
  refetch: () => Promise<void>;
};

function useEvents(params: EventListParams): UseQueryResult<PaginatedResponse<EventSummary>> {
  const [data, setData] = useState<PaginatedResponse<EventSummary>>();
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<ApiError | null>(null);

  const fetchEvents = useCallback(async () => {
    setIsLoading(true);
    setError(null);
    try {
      const response = await api.get("/events", { params });
      setData(response.data);
    } catch (err) {
      setError(err as ApiError);
    } finally {
      setIsLoading(false);
    }
  }, [params]);

  useEffect(() => { fetchEvents(); }, [fetchEvents]);

  return { data, isLoading, isError: !!error, error, refetch: fetchEvents };
}
```

### Mutation Hook

```typescript
type UseMutationResult<TData, TInput> = {
  mutate: (input: TInput) => Promise<TData>;
  isLoading: boolean;
  error: ApiError | null;
  reset: () => void;
};

function useCreateEvent(): UseMutationResult<Event, CreateEventInput> {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<ApiError | null>(null);

  const mutate = useCallback(async (input: CreateEventInput) => {
    setIsLoading(true);
    setError(null);
    try {
      const response = await api.post("/events", input);
      return response.data;
    } catch (err) {
      setError(err as ApiError);
      throw err;
    } finally {
      setIsLoading(false);
    }
  }, []);

  return { mutate, isLoading, error, reset: () => setError(null) };
}
```

## Component Props Patterns

### List Item Props

```typescript
type EventCardProps = {
  event: EventSummary;
  variant?: "default" | "compact";
  selected?: boolean;
  onClick?: (event: EventSummary) => void;
  onEdit?: (event: EventSummary) => void;
  onDelete?: (event: EventSummary) => void;
};

type CrewRowProps = {
  member: CrewMember;
  assignment?: CrewAssignment;
  onAssign?: (member: CrewMember) => void;
  onRemove?: (assignment: CrewAssignment) => void;
};
```

### Form Props

```typescript
type EventFormProps = {
  initialValues?: Partial<Event>;
  onSubmit: (values: CreateEventInput | UpdateEventInput) => Promise<void>;
  onCancel: () => void;
  isSubmitting?: boolean;
};

type CreateEventInput = {
  name: string;
  date: string;
  startTime?: string;
  endTime?: string;
  venueId?: string;
  clientId?: string;
  description?: string;
};

type UpdateEventInput = Partial<CreateEventInput> & {
  status?: EventStatus;
};
```

### State Component Props

```typescript
type LoadingStateProps = {
  variant: "card" | "table" | "list";
  count?: number;
};

type EmptyStateProps = {
  title: string;
  description?: string;
  icon?: IconName;
  action?: {
    label: string;
    onClick: () => void;
  };
};

type ErrorStateProps = {
  error: ApiError;
  onRetry?: () => void;
};
```
