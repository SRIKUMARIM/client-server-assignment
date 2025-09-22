# Overview

This is a full-stack car database management system built with Express.js and React. The application allows users to create, read, update, and delete car records with a modern web interface. It features a Node.js/Express backend API with PostgreSQL database storage using Drizzle ORM, and a React frontend with shadcn/ui components for a polished user experience.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The client is built with **React 18** using TypeScript and follows a component-based architecture:

- **Routing**: Uses Wouter for lightweight client-side routing
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent design
- **Forms**: React Hook Form with Zod validation for type-safe form handling
- **Build Tool**: Vite for fast development and optimized builds

The frontend structure separates concerns with dedicated folders for components, pages, hooks, and utilities. The UI components are from shadcn/ui providing accessible, customizable components built on Radix UI primitives.

## Backend Architecture
The server uses **Express.js** with TypeScript in a RESTful API pattern:

- **Framework**: Express.js with middleware for JSON parsing, CORS, and error handling
- **Database Access**: Drizzle ORM for type-safe database operations
- **Validation**: Zod schemas for request/response validation
- **Architecture Pattern**: Repository pattern with storage abstraction layer
- **Development**: Hot reloading with tsx for TypeScript execution

The API follows REST conventions with endpoints for CRUD operations on car resources. Error handling is centralized with proper HTTP status codes and structured error responses.

## Data Storage
The application uses **PostgreSQL** as the primary database:

- **ORM**: Drizzle ORM for schema definition and query building
- **Migrations**: Drizzle Kit for database schema migrations
- **Connection**: Neon serverless PostgreSQL with connection pooling
- **Schema**: Defined in shared TypeScript files with Zod validation schemas

The database schema includes tables for users and cars, with the cars table containing fields for name, year, model, and mileage. UUID primary keys are used for all entities.

## Development and Build Process
The project uses a monorepo structure with shared TypeScript definitions:

- **Development**: Concurrent development server with hot reloading
- **Build Process**: Vite builds the frontend, esbuild bundles the backend
- **TypeScript**: Shared types and schemas between frontend and backend
- **Package Management**: npm with unified dependency management

The build process creates optimized bundles for production deployment, with the frontend served as static files and the backend as a Node.js application.

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Drizzle ORM**: TypeScript ORM for database operations and migrations

## UI and Styling
- **shadcn/ui**: Comprehensive React component library built on Radix UI
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **Radix UI**: Accessible component primitives for complex UI elements
- **Lucide React**: Icon library for consistent iconography

## Development Tools
- **Vite**: Fast build tool and development server
- **TanStack Query**: Server state management and caching
- **React Hook Form**: Form handling with validation
- **Zod**: Runtime type validation and schema definition
- **TypeScript**: Static type checking and enhanced developer experience

## Deployment and Runtime
- **Node.js**: Server runtime environment
- **Express.js**: Web application framework
- **WebSocket Support**: For database connections via ws package
- **CORS**: Cross-origin resource sharing support