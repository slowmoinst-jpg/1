# Trade Representative PWA

## Overview

This is a Progressive Web Application (PWA) designed for trade representatives (sales reps) to manage customer relationships, create orders, track visits, and handle promotional campaigns. The application is built as a mobile-first solution with offline capabilities, optimized for field sales operations.

The system enables sales representatives to:
- Browse and manage customer accounts with geolocation support
- Create and submit orders with item selection, pricing, and promotional offers
- Track customer visits with check-in/check-out functionality
- View dashboard statistics and performance metrics
- Work offline with sync capabilities when connection is restored

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework Stack:**
- **React 18** with TypeScript for type-safe component development
- **Vite** as the build tool and development server
- **Wouter** for lightweight client-side routing
- **TanStack Query (React Query)** for server state management, caching, and data synchronization

**UI Component System:**
- **shadcn/ui** component library built on Radix UI primitives
- **Tailwind CSS** for utility-first styling with custom design tokens
- **Material Design 3** principles for mobile-first, data-dense interfaces
- Custom theme system supporting light/dark modes via CSS variables

**State Management Approach:**
- Server state managed through React Query with automatic caching and background refetching
- Local component state using React hooks
- No global state management library (Redux, Zustand) - relies on React Query's cache as source of truth

**Key Design Patterns:**
- Mobile-first responsive design with bottom navigation for primary actions
- Optimistic UI updates for offline-first experience
- Reusable component architecture with composition pattern
- Form handling via React Hook Form with Zod validation

### Backend Architecture

**Server Framework:**
- **Express.js** on Node.js for RESTful API endpoints
- **TypeScript** for type-safe server-side code
- Development mode uses Vite's middleware mode for HMR (Hot Module Replacement)

**API Design:**
- RESTful endpoints under `/api/v1/*` namespace
- Basic HTTP Authentication simulating 1C ERP integration
- Shared TypeScript types between client and server via `@shared` folder
- Response format: JSON with consistent error handling

**Authentication:**
- Basic Auth middleware protecting all API routes
- Mock credentials for development (configurable via environment variables)
- User context attached to requests after authentication

**Data Access Layer:**
- Abstract storage interface (`IStorage`) defining data operations
- Separation of concerns: routes handle HTTP, storage handles data logic
- Support for filtering, pagination, and complex queries at the storage layer

### Data Storage Solutions

**Database:**
- **PostgreSQL** as the primary database (via Neon serverless driver)
- **Drizzle ORM** for type-safe database queries and schema management
- Schema definition in TypeScript with automatic type inference

**Schema Design:**
- **Users table:** Trade representatives with role-based access
- **Customers table:** Client accounts with geolocation, credit limits, and sales rep assignments
- **Items table:** Product catalog with pricing, stock levels, and categorization
- **Orders table:** Order headers with customer reference, status tracking, and geolocation
- **OrderItems table:** Line items with quantity (pieces/packages), pricing, and discounts
- **OrderPromos table:** Applied promotional offers linked to orders
- **Visits table:** Customer visit tracking with check-in/check-out times and notes
- **Promos table:** Promotional campaign definitions with conditions and gifts

**Data Validation:**
- Zod schemas generated from Drizzle table definitions using `drizzle-zod`
- Client and server share validation rules via `@shared/schema`
- Type-safe inserts with `InsertSchema` patterns

### External Dependencies

**Third-Party UI Libraries:**
- **Radix UI:** Unstyled, accessible component primitives (dialogs, dropdowns, popovers, etc.)
- **Lucide React:** Icon library for consistent iconography
- **cmdk:** Command palette component
- **embla-carousel-react:** Touch-friendly carousel component
- **react-day-picker:** Calendar/date picker component

**Utility Libraries:**
- **class-variance-authority (CVA):** Type-safe variant-based component styling
- **clsx** and **tailwind-merge:** Conditional className composition
- **date-fns:** Date manipulation and formatting
- **nanoid:** Unique ID generation

**Database & ORM:**
- **@neondatabase/serverless:** PostgreSQL driver optimized for serverless environments
- **drizzle-orm:** TypeScript ORM with schema-first approach
- **drizzle-kit:** CLI tool for migrations and schema management
- **connect-pg-simple:** PostgreSQL session store for Express (if sessions are added)

**Development Tools:**
- **@replit/vite-plugin-runtime-error-modal:** Development error overlay
- **@replit/vite-plugin-cartographer:** Replit-specific development tooling
- **tsx:** TypeScript execution for development server
- **esbuild:** Fast JavaScript bundler for production builds

**Font Integration:**
- **Roboto font family** loaded from Google Fonts CDN (400, 500, 700 weights)
- System font fallbacks for offline scenarios

**PWA Capabilities:**
- Manifest file (`/public/manifest.json`) for installable app experience
- Service worker support (infrastructure present, implementation may be added)
- Offline-first architecture with sync indicators
- Geolocation API integration for visit tracking and customer location

**1C ERP Integration (Simulated):**
- Basic Auth credentials simulate authentication against 1C system
- API designed to mirror expected 1C data exchange patterns
- Mock data storage can be replaced with actual 1C HTTP API calls
- Customer IDs include `id1C` field for mapping to external ERP system

**Notable Architectural Decisions:**
- **Monorepo structure:** Client, server, and shared code in single repository
- **Path aliases:** `@/` for client, `@shared/` for shared types, `@assets/` for static files
- **Mobile-first:** Bottom navigation, touch-optimized controls, geolocation features
- **Offline support:** React Query cache persistence, sync status indicators
- **Type safety:** End-to-end TypeScript from database schema to UI components