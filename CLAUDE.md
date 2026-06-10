# CLAUDE.md — Carameli Frontend UI

## Project Overview

**Carameli** is a web-based PWA platform for managing a bakery business. It enables recipe management, cost calculation, quote generation, client management, and order tracking.

This repository contains the **frontend PWA**, built with React 19, TypeScript, Vite, TailwindCSS, and shadcn/ui.

- **Purpose**: Provide an intuitive, responsive interface for bakery business management on desktop and mobile.
- **Target users**: Business administrator (single-role MVP).
- **Business goals**: Eliminate manual cost errors, standardize quotes, manage delivery schedules, and enable recipe scaling.
- **Key features**: Login, dashboard, ingredients CRUD, indirect costs CRUD, molds CRUD, tags CRUD, clients CRUD, recipes (composite with cost display), quote generator, order management (with status workflow), calendar (monthly/weekly), PWA offline support.
- **Success criteria**: Fully responsive, installable as PWA, real-time cost calculation in quote generator, intuitive order management with visual status tracking.

---

## Product Vision

- **Core principles**: Accuracy, simplicity, mobile-first, offline-resilient.
- **UX principles**: Clear data presentation, guided workflows (quote generator wizard), visual status indicators, minimal clicks for common tasks.
- **Long-term goals**: Multi-user roles, inventory management, PDF export, recipe versioning, production planning dashboards.

---

## Technology Stack

| Layer | Technology |
|---|---|
| **Framework** | React 19 with TypeScript |
| **Build Tool** | Vite 6+ |
| **Routing** | React Router 7 |
| **Server State** | TanStack Query 5+ |
| **HTTP Client** | Axios 1+ |
| **Forms** | React Hook Form 7+ |
| **Validation** | Zod 3+ |
| **Styling** | TailwindCSS 4+ |
| **Component Library** | shadcn/ui (Radix primitives) |
| **PWA** | vite-plugin-pwa |
| **Icons** | lucide-react |
| **Date Handling** | date-fns |

---

## Architecture

### High-Level Design

```
Browser ──> React PWA ──HTTP──> NestJS API ──Prisma──> PostgreSQL
                │
          ┌─────┴──────┐
          │ Service     │
          │ Worker      │
          └────────────┘
```

### Component Architecture

```
App
├── Providers (QueryClient, Auth, Router, Theme)
├── Layout (Sidebar + Header + Main content)
│   ├── Sidebar (navigation links, logout)
│   ├── Header (breadcrumbs, user info)
│   └── <Outlet /> (page content from router)
└── Pages
    ├── LoginPage
    ├── DashboardPage
    ├── IngredientsPage (list + CRUD dialogs)
    ├── IndirectCostsPage
    ├── MoldsPage
    ├── TagsPage
    ├── ClientsPage
    ├── RecipesPage (list + detail + form)
    ├── QuotesPage (generator + list + detail)
    ├── OrdersPage (list + detail + status changes)
    └── CalendarPage (monthly + weekly views)
```

### Data Flow

1. User interaction triggers a TanStack Query mutation or query.
2. React Hook Form manages form state with Zod validation.
3. Custom service functions call Axios (which injects JWT and handles 401).
4. TanStack Query caches server state, invalidates on mutations.
5. Components render from TanStack Query cache — no manual state management for server data.
6. Form submissions use `useMutation` with `onSuccess` invalidation and toast notifications.

### State Management Philosophy

- **Server state**: TanStack Query (single source of truth, caching, refetching, optimistic updates).
- **Form state**: React Hook Form (local, isolated per form).
- **UI state**: React `useState` / `useReducer` (dialogs, toggles, modals).
- **Global auth state**: React Context (token, user info, login/logout methods).
- No Redux, no Zustand — unnecessary for this application's complexity.

---

## Repository Structure

```
carameli-ui/
├── public/
│   ├── manifest.json          # PWA manifest
│   ├── icons/                 # PWA icons (192x192, 512x512)
│   ├── favicon.ico
│   └── offline.html           # Offline fallback page
├── src/
│   ├── main.tsx               # Entry point
│   ├── App.tsx                # Root component with providers
│   ├── index.css              # Tailwind imports + global styles
│   ├── vite-env.d.ts
│   ├── lib/
│   │   ├── api.ts             # Axios instance with interceptors
│   │   ├── auth.ts            # Auth context + provider
│   │   ├── utils.ts           # cn() helper, misc utilities
│   │   └── validations.ts     # Zod schemas shared across forms
│   ├── hooks/
│   │   ├── use-ingredients.ts # TanStack Query hooks per module
│   │   ├── use-recipes.ts
│   │   ├── use-quotes.ts
│   │   ├── use-orders.ts
│   │   ├── use-clients.ts
│   │   ├── use-molds.ts
│   │   ├── use-tags.ts
│   │   ├── use-indirect-costs.ts
│   │   ├── use-dashboard.ts
│   │   └── use-calendar.ts
│   ├── types/
│   │   ├── ingredient.ts      # TypeScript interfaces matching API DTOs
│   │   ├── recipe.ts
│   │   ├── quote.ts
│   │   ├── order.ts
│   │   ├── client.ts
│   │   ├── mold.ts
│   │   ├── tag.ts
│   │   ├── indirect-cost.ts
│   │   └── api.ts             # Pagination, error response types
│   ├── components/
│   │   ├── ui/                # shadcn/ui primitives (button, input, card, etc.)
│   │   ├── layout/
│   │   │   ├── sidebar.tsx
│   │   │   ├── header.tsx
│   │   │   ├── app-layout.tsx
│   │   │   └── protected-route.tsx
│   │   ├── shared/
│   │   │   ├── data-table.tsx  # Reusable table component
│   │   │   ├── search-input.tsx
│   │   │   ├── confirm-dialog.tsx
│   │   │   ├── loading-skeleton.tsx
│   │   │   ├── empty-state.tsx
│   │   │   ├── error-state.tsx
│   │   │   └── status-badge.tsx
│   │   └── forms/
│   │       ├── ingredient-form.tsx
│   │       ├── recipe-form.tsx
│   │       ├── recipe-ingredient-row.tsx
│   │       ├── recipe-subrecipe-row.tsx
│   │       ├── recipe-indirect-cost-row.tsx
│   │       ├── quote-generator.tsx
│   │       ├── order-form.tsx
│   │       └── client-form.tsx
│   ├── pages/
│   │   ├── login.tsx
│   │   ├── dashboard.tsx
│   │   ├── ingredients.tsx
│   │   ├── indirect-costs.tsx
│   │   ├── molds.tsx
│   │   ├── tags.tsx
│   │   ├── clients.tsx
│   │   ├── recipes.tsx
│   │   ├── recipe-detail.tsx
│   │   ├── quotes.tsx
│   │   ├── quote-detail.tsx
│   │   ├── orders.tsx
│   │   ├── order-detail.tsx
│   │   └── calendar.tsx
│   ├── router/
│   │   └── index.tsx          # React Router route definitions
│   └── constants/
│       └── index.ts           # API base URL, enums, route paths
├── .env.example
├── .gitignore
├── index.html
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.ts
├── postcss.config.js
├── components.json            # shadcn/ui config
├── package.json
└── README.md
```

### Structure Rules

- Pages are flat files in `pages/` — one file per route.
- Components in `components/` — split into `ui/` (primitives), `shared/` (reusable app components), `forms/` (form components).
- Hooks are per-domain in `hooks/` — each file exports TanStack Query hooks for one API resource.
- Types mirror the API DTO structure exactly.
- `lib/` contains configuration and setup code (Axios, auth context, utilities).

---

## Frontend Standards

### Components

- **Pages** are route-level components. They compose shared components and forms. Pages handle data fetching via hooks and pass data down.
- **Shared components** are reusable across pages (tables, dialogs, skeletons). They accept props only — no data fetching.
- **Form components** contain React Hook Form logic and render shadcn/ui form fields. They emit data via `onSubmit` callbacks.
- **UI components** are shadcn/ui primitives — do not modify them directly. Configure via Tailwind classes or the `cn()` utility.
- One component per file. File name matches component name (PascalCase).

### State Management

- **Server state**: Use TanStack Query hooks (`useQuery`, `useMutation`, `useQueryClient`).
- **Pattern per resource**:
  ```typescript
  // hooks/use-ingredients.ts
  export function useIngredients(page: number, limit: number) {
    return useQuery({
      queryKey: ['ingredients', { page, limit }],
      queryFn: () => ingredientsService.findAll(page, limit),
    });
  }

  export function useCreateIngredient() {
    const queryClient = useQueryClient();
    return useMutation({
      mutationFn: (data: CreateIngredientDto) => ingredientsService.create(data),
      onSuccess: () => queryClient.invalidateQueries({ queryKey: ['ingredients'] }),
    });
  }
  ```
- **Mutation side effects**: always show toast on success/error, invalidate related queries.
- **Optimistic updates**: for status changes (orders) to provide immediate UI feedback.

### Routing

- Use React Router 7 with `createBrowserRouter`.
- All routes (except `/login`) wrapped in `ProtectedRoute` component.
- Route paths:
  - `/login` — public
  - `/dashboard` — protected
  - `/ingredients` — protected
  - `/indirect-costs` — protected
  - `/molds` — protected
  - `/tags` — protected
  - `/clients` — protected
  - `/recipes` — protected (list)
  - `/recipes/:id` — protected (detail)
  - `/recipes/new` — protected (create)
  - `/recipes/:id/edit` — protected (edit)
  - `/quotes` — protected (list)
  - `/quotes/:id` — protected (detail)
  - `/quotes/new` — protected (generator)
  - `/orders` — protected (list)
  - `/orders/:id` — protected (detail)
  - `/orders/new` — protected (create from quote)
  - `/calendar` — protected

### API Communication

- **Axios instance** configured in `lib/api.ts`:
  ```typescript
  const api = axios.create({ baseURL: import.meta.env.VITE_API_URL });
  api.interceptors.request.use((config) => {
    const token = localStorage.getItem('token');
    if (token) config.headers.Authorization = `Bearer ${token}`;
    return config;
  });
  api.interceptors.response.use(
    (response) => response,
    (error) => {
      if (error.response?.status === 401) {
        localStorage.removeItem('token');
        window.location.href = '/login';
      }
      return Promise.reject(error);
    }
  );
  ```
- One service function per API call, grouped by resource:
  ```typescript
  // Ingredients service (in hooks file or separate services/ file)
  const ingredientsService = {
    findAll: (page: number, limit: number) => api.get('/ingredients', { params: { page, limit } }).then(r => r.data),
    findOne: (id: string) => api.get(`/ingredients/${id}`).then(r => r.data),
    create: (data: CreateIngredientDto) => api.post('/ingredients', data).then(r => r.data),
    update: (id: string, data: UpdateIngredientDto) => api.put(`/ingredients/${id}`, data).then(r => r.data),
    remove: (id: string) => api.delete(`/ingredients/${id}`).then(r => r.data),
  };
  ```

### Forms

- Use React Hook Form with Zod resolver: `zodResolver(schema)`.
- All schemas defined in `lib/validations.ts` or co-located with form components.
- Example pattern:
  ```typescript
  const ingredientSchema = z.object({
    name: z.string().min(1, 'Name is required'),
    category: z.string().min(1, 'Category is required'),
    purchaseUnit: z.string().min(1, 'Unit is required'),
    purchaseQuantity: z.coerce.number().positive('Must be positive'),
    purchasePrice: z.coerce.number().positive('Must be positive'),
  });
  type IngredientFormData = z.infer<typeof ingredientSchema>;
  ```
- Use shadcn/ui `FormField`, `FormItem`, `FormLabel`, `FormControl`, `FormMessage` components.
- Submit buttons show loading state during mutation.

### Validation

- Zod for all form validation — schemas defined near the form or in `lib/validations.ts`.
- Frontend validation mirrors backend DTO validation but is permissive (backend is the source of truth).
- Server validation errors (400 responses) are displayed on the respective form fields.
- Number inputs use `z.coerce.number()` for string-to-number coercion from input fields.

### Accessibility

- Use semantic HTML (`<nav>`, `<main>`, `<header>`, `<table>`, `<button>`).
- All interactive elements keyboard-navigable.
- Form inputs have associated labels (shadcn/ui handles this).
- Loading states use `aria-busy` attributes.
- Color alone never conveys information (status badges use icons + text).
- Images have `alt` text.

### Performance Optimization

- TanStack Query handles caching and deduplication automatically.
- List pages use pagination (not infinite scroll for MVP).
- Lazy-loaded routes with `React.lazy()` and `Suspense`.
- Images lazy-loaded with `loading="lazy"`.
- shadcn/ui components are tree-shaken (import only what you use).
- PWA service worker caches static assets for instant loading.

### Error Handling

- **API errors**: TanStack Query `onError` callbacks show toast notifications.
  ```typescript
  useMutation({
    mutationFn: ...,
    onError: (error: AxiosError<{ message: string }>) => {
      toast({ variant: 'destructive', title: 'Error', description: error.response?.data?.message ?? 'Something went wrong' });
    },
  });
  ```
- **Query errors**: Components check `isError` state and render `ErrorState` component with retry button.
- **Form errors**: Zod validation errors shown inline on form fields.
- **Network errors**: Axios interceptor catches 401 (redirect to login), generic errors show toast.
- **404 pages**: Catch-all route with "Not Found" page.

### Loading States

- Every page shows a loading skeleton (not a spinner) while queries are pending.
- Use `Skeleton` from shadcn/ui for table rows, cards, and form placeholders.
- Mutations show loading state on the submit button.
- No full-page spinners — only targeted loading indicators.

### Empty States

- Every list page renders an `EmptyState` component when data array is empty.
- `EmptyState` shows an illustration/icon, a message, and a CTA button.
- Example: "No ingredients yet. Create your first ingredient."

---

## PWA Standards

- Use `vite-plugin-pwa` for PWA configuration.
- Generate icons for all required sizes (192x192, 512x512).
- Service worker strategy:
  - **Static assets**: Cache-first (instant load on repeat visits).
  - **API calls**: Network-first with cache fallback (stale data when offline).
  - **Offline page**: Displayed when no network and resource not cached.
- Manifest: app name "Carameli", theme color matching brand, display "standalone".
- Register update prompt for when new service worker is available.

---

## Security Standards

- JWT stored in `localStorage` (acceptable for SPA with no sensitive PII).
- Token attached to every request via Axios interceptor.
- 401 response clears token and redirects to login.
- No sensitive data stored in browser storage beyond the JWT.
- All forms validate before submission — but never trust client-side validation alone.
- Environment variables for API URL — never hardcode.

---

## Infrastructure & Deployment

### Environment Variables

| Variable | Description |
|---|---|
| `VITE_API_URL` | Backend API base URL |
| `VITE_APP_NAME` | App name (default: "Carameli") |

### Docker Strategy

- Multi-stage Dockerfile: build stage (Node) → nginx stage (serve static files).
- Nginx config for SPA routing (fallback to `index.html` for all routes).
- Serve over HTTPS via Coolify/Traefik reverse proxy.

### Deployment

- Built as static files, served via nginx.
- Deployed via Coolify on VPS.
- Auto-deploy from `main` branch.

---

## Performance Requirements

- Lighthouse score: >90 for all categories (PWA, Performance, Accessibility, Best Practices).
- First contentful paint: <1.5s on 3G.
- Time to interactive: <3s on 3G.
- Bundle size: <200kB initial JS (gzipped).
- All list pages render within 500ms of data arrival.
- Quote generator recalculates cost display within 100ms of input change (client-side calculation based on fetched data).

---

## Testing Standards

- **Component tests**: Vitest + React Testing Library.
- **Hook tests**: Vitest + renderHook.
- **E2E tests**: Playwright (planned for later phases).
- **Coverage target**: 70% overall.
- Test files co-located: `component-name.test.tsx`.
- Focus on testing user behavior, not implementation details.
- Mock API calls with MSW (Mock Service Worker).

---

## Code Style Standards

### TypeScript Rules

- Strict mode enabled in `tsconfig.json`.
- Explicit types on all function parameters and return types.
- Prefer `interface` for props and component APIs, `type` for unions and complex types.
- No `any` — use `unknown` with type guards.
- Use `const` for values that never change.

### Naming Conventions

- Components: PascalCase (`IngredientForm`, `DataTable`).
- Files: kebab-case for pages and hooks (`ingredients.tsx`, `use-ingredients.ts`).
- Hooks: `use` prefix (`useIngredients`, `useCreateIngredient`).
- Functions: camelCase.
- Constants: UPPER_SNAKE_CASE.
- CSS classes: Tailwind utility classes directly in JSX.

### Import Organization

1. React and external libraries
2. TanStack Query / React Router
3. Components (`@/components/...`)
4. Hooks (`@/hooks/...`)
5. Types (`@/types/...`)
6. Lib (`@/lib/...`)
7. Relative imports
8. Blank line between groups

### CSS Conventions

- TailwindCSS exclusively — no CSS modules, no styled-components, no CSS-in-JS.
- Use the `cn()` utility from `lib/utils.ts` for conditional class merging.
- Extract repeated class patterns into components, not CSS classes.
- Use shadcn/ui's `className` prop for component customization.
- Avoid custom CSS files except for Tailwind directives in `index.css`.

---

## Development Workflow

### Branch Strategy

- `main` — production-ready, protected.
- `develop` — integration branch.
- Feature branches: `feat/module-name` (e.g., `feat/recipes-page`).
- Bug fixes: `fix/issue-description`.
- Branch from `develop`, PR into `develop`.

### Pull Request Requirements

- Title: `CAPP-N: Short description`.
- Description links to issue number (`Closes #N`).
- All acceptance criteria from the issue must be met.
- Tests pass and coverage maintained.
- No lint errors.
- At least one reviewer approval.
- Component screenshots attached for UI changes.

### Code Review Standards

- Verify loading, empty, error states exist.
- Verify form validation rules match backend.
- Verify mobile responsiveness.
- Check for hardcoded strings that should be constants.
- Ensure all user-facing text is in Spanish (per PRD).
- Verify PWA manifest updates if adding new routes.

---

## AI Assistant Instructions

- The PRDs are the source of truth for all business rules and features.
- Follow the established page + hooks + components pattern — do not create new state management approaches.
- Every data-fetching page must handle: loading (skeleton), empty (empty state), error (error state with retry), and success states.
- Use TanStack Query for all API communication — never call Axios directly in components.
- Form components use React Hook Form with Zod — never use uncontrolled forms or custom validation.
- The quote generator must show live cost updates as the user changes recipe, mold, or margin.
- Order status changes must show a confirmation dialog before executing.
- Maintain Spanish text for all UI labels, messages, and notifications (per business requirements).
- Keep PWA configuration updated when adding new routes or assets.
- Run `npm run lint`, `npm run typecheck`, and `npm run build` before considering a task complete.

---

## Decision-Making Principles

1. **Mobile-first**: Design and develop for mobile screens first, then enhance for desktop. The sidebar collapses, tables have horizontal scroll, forms stack vertically.

2. **Progressive enhancement**: Core functionality works without JavaScript (forms submit, links navigate). PWA features enhance the experience.

3. **Server state is truth**: Never duplicate server data in local state. Always derive from TanStack Query cache.

4. **Consistency over creativity**: Use shadcn/ui components for everything. Do not create custom styled elements when a library component exists.

5. **Minimal dependencies**: Before adding a new npm package, ask: "Can this be done with React, TanStack Query, or a shadcn/ui extension?" If yes, don't add the package.

6. **Form-first UX**: All data entry uses validated forms with clear feedback. No inline editing or drag-and-drop for MVP.

7. **Offline resilience**: The PWA service worker should cache recently viewed data. Users should see cached data (with freshness indicator) rather than an error when offline.

8. **Test user flows, not implementation**: Test that the user can create a recipe, generate a quote, and convert it to an order. Don't test that specific internal functions were called.
