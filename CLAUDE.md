# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Integrador** is a restaurant management system monorepo with two Progressive Web Applications for restaurant operations. The system enables multi-branch restaurant management (Dashboard) and collaborative table ordering (pwaMenu).

### Monorepo Structure

```
integrador/
├── Dashboard/     # Admin dashboard for restaurant management (port 5177)
├── pwaMenu/       # Customer-facing shared menu PWA (port 5176)
└── backend/       # FastAPI backend (placeholder, not yet implemented)
```

Each frontend project has its own `CLAUDE.md` with detailed implementation guidance. Refer to those files when working within a specific project.

## Shared Technology Stack

Both frontend projects use:
- React 19 + TypeScript 5.9 (strict mode)
- Vite 7 + Tailwind CSS 4
- Zustand 5 with localStorage/sessionStorage persistence
- ESLint 9 with TypeScript support

## Quick Start Commands

```bash
# Dashboard (admin panel)
cd Dashboard && npm run dev    # port 5177

# pwaMenu (customer menu)
cd pwaMenu && npm run dev      # port 5176
```

Both projects: `npm run build`, `npm run lint`, `npm run preview`

## Data Model

```
Restaurant (1) → Branch (N) → Category (N) → Subcategory (N) → Product (N)
                      ↑                                              ↓
                Promotion (M:N)                              BranchPrice (N)
```

Dashboard manages this hierarchy; pwaMenu consumes it for customer ordering.

## Critical Zustand Pattern

Both projects enforce this pattern to avoid infinite re-renders:

```typescript
// Correct: Use selectors
const items = useStore(selectItems)
const addItem = useStore((s) => s.addItem)

// Wrong: Never destructure
// const { items } = useStore()

// Derived data: Always use useMemo
const filtered = useMemo(() => items.filter(i => i.active), [items])
```

pwaMenu additionally requires `useShallow` for object selectors.

## Project-Specific Details

- **Dashboard/CLAUDE.md**: Branch-scoped data, cascade delete service, 13 Zustand stores (includes badgeStore, sealStore), accessibility patterns
- **pwaMenu/CLAUDE.md**: Modular tableStore, i18n (es/en/pt), PWA caching strategies, optimistic updates, React 19 patterns, cart counter fix

## React 19 Improvements (2025-12-28)

Recent comprehensive improvements leveraging React 19 features:

### pwaMenu
- **Document Metadata**: All 3 pages have dynamic `<title>` and `<meta>` tags
- **useTransition**: SearchBar (non-blocking search), Home (category navigation)
- **Multi-tab sync**: Storage event listener with `syncFromStorage()` method
- **Session TTL**: Activity-based expiry (8h inactivity) via `last_activity` field
- **Memory leak coverage**: 100% (useAriaAnnounce, event listeners, timers)

### Dashboard
- **Document Metadata**: 4 main pages (Dashboard, Branches, Categories, Products)
- **useActionState**: Restaurant form (FormData-based, type-safe)
- **Type-safe forms**: Migrated from useState to useActionState pattern

### Critical Patterns Established

**Multi-tab synchronization:**
```typescript
// In App.tsx - listen for storage changes from other tabs
useEffect(() => {
  const handleStorage = (event: StorageEvent) => {
    if (event.key === 'pwamenu-table-storage') {
      syncFromStorage()  // Merge cart items using Map deduplication
    }
  }
  window.addEventListener('storage', handleStorage)
  return () => window.removeEventListener('storage', handleStorage)
}, [syncFromStorage])
```

**Non-blocking UI with useTransition:**
```typescript
// SearchBar pattern
const [isPending, startTransition] = useTransition()
useEffect(() => {
  startTransition(() => {
    onSearch(debouncedQuery)  // Low-priority update
  })
}, [debouncedQuery])
// Visual feedback: className={isPending ? 'text-primary animate-pulse' : 'text-muted'}
```

**Modern forms with useActionState:**
```typescript
// Dashboard Restaurant.tsx pattern
const submitAction = async (_prevState: FormState, formData: FormData) => {
  const data = { name: formData.get('name') as string, /* ... */ }
  const validation = validate(data)
  if (!validation.isValid) return { errors: validation.errors }
  // Submit logic
  return { isSuccess: true }
}
const [state, formAction, isPending] = useActionState(submitAction, {})
// <form action={formAction}>, <Input error={state.errors?.name} />
```

## Conventions

- UI language: Spanish
- Code comments: English
- Dark theme with orange (#f97316) accent
- TypeScript strict mode with no unused variables
- Logging via centralized `utils/logger.ts` module loggers

## Recent Improvements (2025-12-28)

### Dashboard - Badge Management System
- **New Feature**: Complete CRUD for product badges/insignias
- **Store**: badgeStore.ts with 4 predefined badges (Nuevo, Popular, Chef's Choice, Especial del Día)
- **Navigation**: Added "Insignia" menu item under Productos in sidebar
- **Products Form**: Badge field now uses Select dropdown with pre-populated options (not free-text Input)
- **Cascade Delete**: Badge references automatically removed from products when badge is deleted
- **UI**: Color picker with live preview, badge status (active/inactive), product usage count

### pwaMenu - Cart Counter Fix
- **Bug Fixed**: Cart icon counter now matches visible items in cart
- **Root Cause**: Items with same product_id + diner_id were duplicated in store but deduplicated in UI
- **Solution**: Modified addToCart() to update quantity instead of creating duplicates
- **Pattern**: One CartItem per product-comensal combination (prevents duplicates at source)
- **Performance**: Fewer items in array, simpler reconciliation logic

## Documentation

Recent comprehensive audits and improvements documented in:
- `CART_COUNT_FIX_2025-12-28.md` - Cart counter synchronization fix (pwaMenu)
- `AUDITORIA_STATUS_2025-12-28.md` - Memory leak and session management fixes (15/15 issues resolved)
- `REACT19_IMPROVEMENTS_2025-12-28.md` - pwaMenu React 19 adoption details
- `REACT19_DASHBOARD_IMPROVEMENTS_2025-12-28.md` - Dashboard React 19 adoption details
- `RESUMEN_MEJORAS_COMPLETO_2025-12-28.md` - Executive summary of all improvements
