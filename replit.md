# Div1 Platform - Replit Guide

## Overview

The Div1 Platform is a full-stack web application built for the Architecture, Engineering, and Construction (AEC) industry. It provides AI-powered tools for project charter creation, stakeholder engagement, and specification management. The platform features a React frontend with TypeScript, Express.js backend, and PostgreSQL database with Drizzle ORM.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes

### January 24, 2025
- **Marketing Landing Page**: Created standalone marketing landing page at `/landing` with lead capture form and CRM integration
- **Lead Generation**: Built comprehensive landing page featuring Div1 capabilities, testimonials, statistics, and demo request form
- **CRM Integration Ready**: Form submission ready for CRM integration with proper data collection and validation
- **Responsive Design**: Mobile-optimized landing page using approved color scheme and consistent branding

### January 23, 2025
- **Charter Flow Simplification**: Updated "Start Charter" button on dashboard to route directly to `/charter-chat` instead of `/engage`
- **New Charter Chat Page**: Created dedicated CharterChat.tsx component with styled project name prompt matching website design
- **Improved UX**: Users now see a styled modal-like project creation form immediately when starting a charter, eliminating the extra step through the engage page
- **Navigation Bar Color**: Updated top navigation bar to use same navy color (#1A2B49) as bottom navigation for consistent branding
- **Authentication Improvements**: Fixed automatic login after signup - users now go directly to dashboard after account creation
- **UUID Compatibility**: Updated user ID generation to use proper UUID format instead of text-based IDs to resolve database validation errors
- **Dashboard Button Updates**: Updated Quick Actions buttons with clearer descriptions and uniform sizing
- **Styled Popup Enhancement**: Replaced simple prompt with styled Dialog component for "Create New Project Charter" button

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: React Router for client-side navigation
- **State Management**: TanStack Query (React Query) for server state
- **UI Components**: shadcn/ui with Radix UI primitives
- **Styling**: Tailwind CSS with custom design tokens
- **Build Tool**: Vite for development and production builds

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **Runtime**: Node.js with ES modules
- **API Pattern**: RESTful endpoints under `/api` prefix
- **Error Handling**: Centralized error middleware
- **Logging**: Custom request/response logging middleware

### Database Architecture
- **Database**: PostgreSQL (configured for Neon serverless)
- **ORM**: Drizzle ORM with connection pooling
- **Migrations**: Drizzle Kit for schema management
- **Connection**: @neondatabase/serverless with WebSocket support

## Key Components

### Core Modules
1. **Charter1 (Engage)**: AI-powered project charter generation through conversational interfaces
2. **Document Processing**: Specification file analysis and compliance checking
3. **Interview System**: Stakeholder engagement with role-based questionnaires
4. **Project Management**: CRUD operations for projects and charters

### Authentication System
- **Provider**: Supabase Auth
- **Context**: React Context API for global auth state
- **Protected Routes**: Auth-gated dashboard and project features
- **User Management**: Sign up, sign in, and profile management

### Data Models
- **Users**: Basic authentication and profile information
- **Projects**: Project metadata, objectives, and sustainability goals
- **Interviews**: Stakeholder interviews linked to projects
- **Profiles**: Extended user profile information

## Data Flow

### Project Charter Creation
1. User initiates conversation through ConversationalInterface
2. AI agent guides through structured questionnaire
3. Responses stored in anonymous or authenticated project records
4. Charter generated with stakeholder-specific interview links
5. Interview responses collected and synthesized into final charter

### Document Processing
1. Files uploaded through DocumentProcessor component
2. Content extracted and analyzed for compliance
3. AI suggestions generated for improvements
4. Users review and approve/reject suggestions
5. Revised specifications generated for download

### Authentication Flow
1. User signs up/signs in through Supabase
2. Auth state managed globally via AuthContext
3. Protected routes redirect to sign-in when unauthenticated
4. User profile and projects loaded on authentication

## External Dependencies

### Third-Party Services
- **Supabase**: Authentication, database hosting, and real-time features
- **Neon**: PostgreSQL database hosting with serverless capabilities
- **shadcn/ui**: Pre-built accessible UI components
- **TanStack Query**: Server state management and caching

### AI/ML Integration
- Conversational AI for project charter guidance
- Document analysis for specification compliance
- Stakeholder interview processing and synthesis

### Development Tools
- **TypeScript**: Type safety across frontend and backend
- **ESBuild**: Fast JavaScript bundling for production
- **Drizzle Kit**: Database schema management
- **Replit Plugins**: Development environment integration

## Deployment Strategy

### Development Environment
- **Dev Server**: Vite dev server for frontend hot reloading
- **API Server**: Express server with tsx for TypeScript execution
- **Database**: Neon PostgreSQL with environment-based connection

### Production Build
1. Frontend built with Vite to `dist/public`
2. Backend bundled with ESBuild to `dist/index.js`
3. Static assets served by Express in production
4. Database migrations applied via `npm run db:push`

### Environment Configuration
- **DATABASE_URL**: PostgreSQL connection string (required)
- **NODE_ENV**: Environment mode (development/production)
- **SUPABASE_URL**: Supabase project URL
- **SUPABASE_ANON_KEY**: Supabase anonymous key

### Folder Structure
```
├── client/              # React frontend
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Route components
│   │   ├── hooks/       # Custom React hooks
│   │   └── contexts/    # React context providers
├── server/              # Express backend
│   ├── routes.ts        # API route definitions
│   ├── storage.ts       # Database abstraction layer
│   └── db.ts           # Database connection setup
├── shared/              # Shared types and schemas
│   └── schema.ts        # Drizzle schema definitions
└── migrations/          # Database migration files
```

The application uses a monorepo structure with shared TypeScript types and clear separation between client and server code. The build process creates a single deployable artifact with both frontend and backend components.