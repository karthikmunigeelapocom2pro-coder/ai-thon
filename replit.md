# Overview

PocketWise is a gamified personal finance app designed to help students manage their money through engaging, game-like features. The application combines traditional budgeting tools with achievement systems, streaks, levels, and challenges to make financial literacy more engaging and educational.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

The frontend is built with React and TypeScript using Vite as the build tool. The application follows a component-based architecture with:

- **UI Framework**: Custom design system built on Radix UI primitives with shadcn/ui components
- **Styling**: Tailwind CSS with custom CSS variables for theming and dark mode support
- **State Management**: TanStack Query for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Forms**: React Hook Form with Zod validation for type-safe form handling

The frontend structure separates concerns into pages, components (dashboard, transactions, layout, UI), hooks, and utilities. The design emphasizes mobile-first responsive design with a bottom navigation pattern for mobile devices.

## Backend Architecture

The backend uses Express.js with TypeScript in a monolithic structure:

- **Server Framework**: Express.js with middleware for JSON parsing, logging, and error handling
- **Database Layer**: Drizzle ORM with PostgreSQL, using Neon Database for cloud hosting
- **API Design**: RESTful API with consistent error handling and response formatting
- **Storage Pattern**: Repository pattern with an IStorage interface for data operations

The server implements comprehensive logging middleware that captures API request/response details and performance metrics.

## Data Storage Solutions

The application uses PostgreSQL as the primary database with Drizzle ORM for type-safe database operations:

- **Users**: Core user data including balance, XP, level, and streak information
- **Transactions**: Financial transactions with categories, amounts, and timestamps
- **Achievements**: Gamification system with unlockable rewards and XP bonuses
- **Savings Goals**: Target-based saving objectives with progress tracking
- **Challenges**: Time-based financial challenges with leaderboard potential

The schema design supports the gamification features with JSON fields for flexible achievement conditions and arrays for unlockable features.

## Authentication and Authorization

Currently implements a simplified demo authentication system with a default student user. The architecture is prepared for session-based authentication using connect-pg-simple for PostgreSQL session storage, though full authentication is not yet implemented.

## External Dependencies

The application integrates several key external services and libraries:

- **Database**: Neon Database (@neondatabase/serverless) for PostgreSQL hosting
- **ORM**: Drizzle with drizzle-zod for schema validation
- **UI Components**: Radix UI primitives for accessible component foundations
- **Styling**: Tailwind CSS with class-variance-authority for component variants
- **Development Tools**: Replit-specific plugins for cartographer and dev banner in development mode
- **Fonts**: Google Fonts integration (Inter, Architects Daughter, DM Sans, Fira Code, Geist Mono)

The application is optimized for deployment on Replit with specific Vite plugins and error handling for the Replit environment.