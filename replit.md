# BeautyHub - Beauty Salon Discovery Platform

## Overview

BeautyHub is a visual-first discovery platform for beauty salons in Zoetermeer, Netherlands. The application helps users find and book appointments at beauty salons offering services like hair styling, nail treatments, lash extensions, and eyebrow shaping. The platform emphasizes visual presentation, verified reviews, and effortless search functionality inspired by Airbnb's discovery patterns and Booking.com's search flows.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build Tools**
- **React 18** with TypeScript for type-safe component development
- **Vite** as the build tool and development server for fast HMR and optimized production builds
- **Wouter** for lightweight client-side routing (instead of React Router)
- **TanStack Query** (React Query) for server state management, caching, and data fetching

**UI Component System**
- **shadcn/ui** component library built on Radix UI primitives
- **Tailwind CSS** for utility-first styling with custom design tokens
- **Class Variance Authority (CVA)** for variant-based component styling
- **Typography**: Plus Jakarta Sans (primary) and Urbanist (secondary) from Google Fonts
- **Color System**: HSL-based theming with CSS variables for light/dark mode support
- **Design Tokens**: Custom spacing scale (2, 4, 8, 12, 16) and consistent border radius values

**State Management Strategy**
- Server state managed through TanStack Query with infinite stale time
- Local UI state managed with React hooks (useState, useReducer)
- No global state management library - keeping state close to components

**Form Handling**
- React Hook Form with Zod schema validation
- Integration with shadcn/ui form components via @hookform/resolvers

### Backend Architecture

**Server Framework**
- **Express.js** running on Node.js with TypeScript
- **ESM modules** (type: "module") for modern JavaScript features
- Custom middleware for request logging and JSON response capturing

**API Design**
- RESTful API endpoints under `/api` prefix
- Resource-based routing (salons, reviews, appointments)
- Request validation using Zod schemas derived from database schema

**Development vs Production**
- **Development**: Vite dev server runs in middleware mode, providing HMR
- **Production**: Static files served from `dist/public`, server bundle in `dist/index.js`
- Separate build processes for client (Vite) and server (esbuild)

### Data Storage Solutions

**Database Strategy**
- **PostgreSQL** as the production database (via Neon serverless driver)
- **Drizzle ORM** for type-safe database queries and schema management
- Schema-first approach with TypeScript types auto-generated from database schema
- Database migrations managed through `drizzle-kit push` command

**Storage Abstraction Layer**
- `IStorage` interface defines data access methods
- `MemStorage` implementation for in-memory storage (development/seeding)
- Designed for easy swapping between in-memory and PostgreSQL implementations
- UUID-based primary keys using `gen_random_uuid()`

**Data Model**
- **Salons**: Core entity with geolocation (latitude/longitude), services array, opening hours JSON, verification status
- **Reviews**: Linked to salons via foreign key, includes rating, service type, verification flag
- **Appointments**: Links salons with customer booking details (name, email, phone, service, date/time)

**Data Seeding**
- Initial seed data loaded on server startup
- Idempotent seeding - checks for existing data before insertion
- Seed data includes pre-populated salons with realistic Dutch content

### Authentication & Authorization

**Current Implementation**
- No authentication system implemented yet
- Appointments identified by email address only
- No user accounts or sessions

**Session Infrastructure (Prepared)**
- `connect-pg-simple` installed for PostgreSQL session store
- Express session configuration ready for future implementation

### External Dependencies

**Database Services**
- **Neon Serverless PostgreSQL** (@neondatabase/serverless) - Cloud-hosted PostgreSQL optimized for serverless
- Connection via `DATABASE_URL` environment variable

**Development Tools**
- **@replit/vite-plugin-runtime-error-modal** - Runtime error overlay for development
- **@replit/vite-plugin-cartographer** - Code navigation in Replit IDE
- **@replit/vite-plugin-dev-banner** - Development environment indicator

**UI Component Dependencies**
- **Radix UI** primitives (@radix-ui/react-*) - Unstyled, accessible components
- **embla-carousel-react** - Touch-friendly carousel component
- **lucide-react** - Icon library
- **date-fns** - Date manipulation and formatting
- **cmdk** - Command palette component

**Build & Development**
- **TypeScript** for type checking (noEmit mode)
- **PostCSS** with Autoprefixer for CSS processing
- **esbuild** for server bundle optimization

**Asset Management**
- Static assets stored in `attached_assets/generated_images/` directory
- Images referenced via path aliases (`@assets`)
- Pre-generated salon and service category images

**Validation**
- **Zod** for runtime type validation
- **drizzle-zod** for auto-generating Zod schemas from database schema

### Key Architectural Decisions

**Monorepo Structure**
- **Rationale**: Single repository contains client, server, and shared code for easier development
- **Shared Code**: Database schema and types in `shared/` directory accessible to both client and server
- **Path Aliases**: TypeScript path mapping (@/, @shared/, @assets) for clean imports

**Visual-First Design**
- **Rationale**: Beauty industry is inherently visual; images drive user decisions
- **Implementation**: Large hero images, aspect-ratio-controlled cards, prominent salon imagery
- **Inspiration**: Airbnb discovery patterns, Instagram visual presentation

**No Database Migrations**
- **Rationale**: Using `drizzle-kit push` for schema synchronization instead of migrations
- **Trade-off**: Simpler development workflow, but no migration history or rollback capability
- **Suitable for**: Early-stage development and prototyping

**Server-Side Rendering (SSR) Not Used**
- **Rationale**: Client-side rendering with TanStack Query provides better DX and simpler deployment
- **Trade-off**: Initial page load requires JavaScript; SEO may be limited
- **Alternative Considered**: Next.js/Remix, but added complexity not justified for current scale

**In-Memory Storage Pattern**
- **Rationale**: Abstraction layer allows development without database setup
- **Implementation**: Interface-based storage with swappable implementations
- **Production Ready**: PostgreSQL implementation can replace MemStorage without API changes