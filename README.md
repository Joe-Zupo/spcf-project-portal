# SPCF Project Portal

A web-based academic project portal for Systems Plus College Foundation (SPCF). The platform provides a centralized place for students to submit academic projects, administrators to review and manage submissions, and visitors to discover approved projects.

## Tech stack

| Category               | Technology           |
| ---------------------- | -------------------- |
| Framework              | Next.js (App Router) |
| UI library             | React                |
| Language               | TypeScript           |
| Styling                | Tailwind CSS         |
| UI components          | shadcn/ui            |
| Forms                  | React Hook Form      |
| Validation             | Zod                  |
| Database               | PostgreSQL           |
| ORM                    | Drizzle ORM          |
| Authentication         | Better Auth          |
| Data tables            | TanStack Table       |
| GitHub integration     | Octokit / GitHub App |
| Object storage         | Cloudflare R2        |
| Email                  | Resend               |
| Package manager        | pnpm                 |
| Linting and formatting | Biome                |

## Project structure

The project follows a **feature-based modular monolith** architecture. Business capabilities are organized into independent feature modules, while shared infrastructure and application-level workflows are kept separate.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    Root["Root"]

    Root --> SRC["src/"]
    Root --> Drizzle["drizzle/<br/>Database migrations"]
    Root --> Public["public/<br/>Static assets"]
    Root --> Tests["tests/"]
    Root --> Tools["tools/<br/>Development tooling"]

    SRC --> App["app/<br/>Next.js routes, pages, layouts, API"]
    SRC --> Application["application/<br/>Cross-feature orchestration"]
    SRC --> Features["features/<br/>Business capabilities"]
    SRC --> Components["components/<br/>Shared UI"]
    SRC --> DB["db/<br/>Database client and schemas"]
    SRC --> Integrations["integrations/<br/>External service adapters"]
    SRC --> Lib["lib/<br/>Shared utilities and configuration"]

    Application --> AppActions["actions/"]
    Application --> Workflows["workflows/"]

    Features --> Auth["auth/"]
    Features --> Accounts["accounts/"]
    Features --> Verification["verification/"]
    Features --> Projects["projects/"]
    Features --> Access["access/"]
    Features --> Notifications["notifications/"]

    Auth --> FeatureStructure["Each feature contains:"]
    Accounts --> FeatureStructure
    Verification --> FeatureStructure
    Projects --> FeatureStructure
    Access --> FeatureStructure
    Notifications --> FeatureStructure

    FeatureStructure --> FeatureComponents["components/"]
    FeatureStructure --> Schemas["schemas/"]
    FeatureStructure --> Server["server/"]

    Server --> Actions["actions/"]
    Server --> DAL["dal/"]
    Server --> Services["services/"]

    Components --> SharedUI["UI, layouts, shared components"]
    DB --> SchemaGroups["Domain-based Drizzle schemas"]

    Integrations --> GitHub["github/"]
    Integrations --> Email["email/ (Resend)"]
    Integrations --> Storage["storage/ (Cloudflare R2)"]

    Tools --> R2Local["r2-local/<br/>Local R2 development environment"]
```

### Directory responsibilities

| Directory         | Responsibility                                                                          |
| ----------------- | --------------------------------------------------------------------------------------- |
| `app/`            | Next.js routing, pages, layouts, and Route Handlers.                                    |
| `application/`    | Coordinates business operations across multiple features through application workflows. |
| `features/`       | Contains the application's business capabilities and their internal implementation.     |
| `components/`     | Shared, domain-agnostic UI components and layouts.                                      |
| `db/`             | Drizzle database client, schema definitions, and database-related infrastructure.       |
| `integrations/`   | Adapters for external services such as GitHub, Resend, and Cloudflare R2.               |
| `lib/`            | Shared utilities and application configuration.                                         |
| `drizzle/`        | Generated database migration files.                                                     |
| `tools/r2-local/` | Independent Wrangler project used to simulate R2 locally during development.            |
| `tests/`          | Automated tests.                                                                        |
| `public/`         | Static assets served by Next.js.                                                        |

### Feature modules

Each feature owns its components, validation schemas, and server-side operations.

The `server/` directory separates three responsibilities:

- **Actions:** Server Actions that act as entry points for frontend mutations.
- **DAL (Data Access Layer):** Database access, authorization checks, and DTO construction.
- **Services:** Feature-level business operations that coordinate data access and enforce business rules.

Not every operation requires all three layers.

### Application workflows

The `application/workflows/` directory contains operations that coordinate multiple features or external integrations.

For example, approving a student's verification may involve approving the submitted document, granting an upload entitlement, inviting the student to the GitHub organization, and sending notifications.

Feature-level business rules remain within their respective features. Application workflows coordinate the larger process.

## Naming conventions

The project uses kebab-case for file and directory names.

Examples:

```text
submit-project.ts
project-card.tsx
request-project-access.ts
project-filters.ts
submit-project.test.ts
drizzle.config.ts
```

Use filenames that describe the file's purpose or operation. Responsibility-based directories already communicate whether a file is an action, service, DAL function, or schema.

Suffixes such as `.schema.ts`, `.service.ts`, and `.test.ts` are allowed when they add useful context.

TypeScript functions and variables use camelCase. Types, interfaces, and React component exports use PascalCase.

## Getting started

### Prerequisites

- Node.js
- pnpm
- A PostgreSQL database

### Installation

Clone the repository and install its dependencies:

```bash
git clone <repository-url>
cd spcf-project-portal
pnpm install
```

### Environment variables

Create a `.env.local` file in the repository root using `.env.example` as a reference.

Configure the required environment variables:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DBNAME"
```

Replace the example connection string with your PostgreSQL credentials.

Do not commit `.env.local` or other files containing actual credentials.

### Running the application

Start the Next.js development server:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

## Local R2 development

The repository includes a separate Wrangler project under `tools/r2-local/` for local R2 simulation.

It uses Wrangler and Miniflare to provide an S3-compatible endpoint for local development.

The Wrangler project is independent of the Next.js application. The application communicates with its local storage endpoint through the AWS SDK.

No Cloudflare deployment is required for this local setup.

Start the local R2 development server in a separate terminal:

```bash
pnpm dev:r2
```

Start both development servers when working on features that require object storage.

## Development commands

| Command       | Description                                 |
| ------------- | ------------------------------------------- |
| `pnpm dev`    | Start the Next.js development server.       |
| `pnpm dev:r2` | Start the local R2 development environment. |
| `pnpm build`  | Create a production build.                  |
| `pnpm start`  | Run the production build.                   |
| `pnpm lint`   | Run Biome checks.                           |
| `pnpm format` | Format files using Biome.                   |

## Additional resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev/)
- [Drizzle ORM Documentation](https://orm.drizzle.team/)
- [Better Auth Documentation](https://www.better-auth.com/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Biome Documentation](https://biomejs.dev/)
- [Cloudflare R2 Documentation](https://developers.cloudflare.com/r2/)
- [Cloudflare Wrangler Documentation](https://developers.cloudflare.com/workers/wrangler/)
- [Bulletproof React](https://github.com/alan2207/bulletproof-react)
