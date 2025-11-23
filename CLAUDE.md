# CLAUDE.md - AI Assistant Guide for Cal.com

This document provides comprehensive guidance for AI assistants working with the Cal.com codebase.

## Project Overview

Cal.com is an open-source scheduling infrastructure platform (Calendly alternative). The codebase is a **Yarn monorepo** using **Turborepo** for build orchestration, with the main web application built on **Next.js**, **tRPC**, **Prisma**, and **Tailwind CSS**.

- **License**: AGPLv3 (core), Enterprise Edition for `/packages/features/ee`
- **Package Manager**: Yarn 3.4.1
- **Node.js**: >=18.x required

## Repository Structure

```
cal.com/
├── apps/
│   ├── web/                    # Main Next.js application (App Router + Pages Router)
│   │   ├── app/               # Next.js App Router pages
│   │   ├── pages/             # Legacy Pages Router
│   │   ├── modules/           # Feature modules (20)
│   │   ├── components/        # React components (17 dirs)
│   │   ├── lib/               # Utilities (19 dirs)
│   │   ├── server/            # Server-side utilities
│   │   └── playwright/        # E2E tests (60+ files)
│   ├── api/
│   │   ├── v1/                # Legacy API
│   │   └── v2/                # NestJS REST API (34 modules)
│   └── ui-playground/         # Component showcase
├── packages/
│   ├── app-store/             # 106 third-party integrations
│   ├── features/              # 41 feature modules
│   ├── lib/                   # Shared utilities (28 dirs)
│   ├── trpc/                  # Type-safe RPC layer
│   ├── prisma/                # Database ORM (90+ models)
│   ├── ui/                    # Component library (47 components)
│   ├── embeds/                # Embed SDK
│   ├── platform/              # Developer platform SDK
│   ├── config/                # Shared configs (ESLint, Prettier, Tailwind)
│   ├── types/                 # TypeScript type definitions
│   └── tsconfig/              # TypeScript config presets
├── playwright.config.ts       # E2E test configuration
├── vitest.config.ts          # Unit test configuration
└── turbo.json                # Turborepo pipeline config
```

## Essential Commands

### Development
```bash
yarn install              # Install dependencies
yarn dx                   # Quick start with Docker (starts Postgres + seeds DB)
yarn dev                  # Start development server (web app only)
yarn dev:api              # Start web + API
yarn dev:console          # Start web + admin console
```

### Database
```bash
yarn prisma studio                              # Open Prisma Studio GUI
yarn workspace @calcom/prisma db-migrate        # Run migrations (dev)
yarn workspace @calcom/prisma db-deploy         # Run migrations (prod)
yarn db-seed                                    # Seed database with test data
```

### Building & Linting
```bash
yarn build                # Build all packages
yarn lint                 # Run ESLint
yarn lint:fix             # Auto-fix lint issues
yarn type-check           # Run TypeScript type checking
yarn format               # Format with Prettier
```

### Testing
```bash
yarn test                 # Run unit tests (Vitest)
yarn tdd                  # Run tests in watch mode
yarn test:ui              # Run tests with UI
yarn e2e                  # Run E2E tests (Playwright)
yarn test-e2e             # Seed DB + run E2E tests
```

### App Store
```bash
yarn create-app           # Create a new app integration
yarn edit-app             # Edit an existing app
yarn delete-app           # Delete an app
yarn app-store:build      # Build app store registry
```

## Code Architecture

### tRPC Router Structure
The tRPC API is organized in `packages/trpc/server/routers/`:

- **Root router**: `_app.ts` - connects all sub-routers
- **Viewer router**: `viewer/_router.tsx` - main user-facing routes (35+ sub-routers)
- **Procedures**: `publicProcedure.ts` (unauthenticated), `authedProcedure.ts` (authenticated)
- **Middlewares**: Session, performance monitoring, rate limiting

Key sub-routers: `bookings`, `eventTypes`, `availability`, `teams`, `workflows`, `calendars`, `apps`, `webhooks`

### Prisma Database Schema
Location: `packages/prisma/schema.prisma` (84KB, 90+ models)

**Core models**: User, EventType, Booking, Attendee, Schedule, Availability, Team, Credential, Workflow, Payment

**Generators**:
- Prisma Client (ORM)
- Zod schemas (auto-generated validation)
- Kysely (type-safe query builder)

### Feature Flags
Location: `packages/features/flags/`

Access via tRPC: `viewer.features`

Key flags: `calendar-cache`, `organizations`, `teams`, `workflows`, `insights`, `attributes`

## Path Aliases

In `apps/web`:
```typescript
~/              → modules/
@components/    → components/
@lib/           → lib/
@server/        → server/
@pages/         → pages/
```

Cross-package:
```typescript
@calcom/ui      → packages/ui
@calcom/lib     → packages/lib
@calcom/trpc    → packages/trpc
@calcom/prisma  → packages/prisma
@ee/            → packages/features/ee
```

## Code Style & Conventions

### TypeScript Configuration
- Strict mode enabled
- `noImplicitAny: true`
- `strictNullChecks: true`
- Base config: `packages/tsconfig/base.json`
- Next.js config: `packages/tsconfig/nextjs.json`

### ESLint Rules (packages/config/eslint-preset.js)
```javascript
// Key rules enforced:
"@typescript-eslint/consistent-type-imports": "error"  // Use type imports
"unused-imports/no-unused-imports": "error"            // No unused imports
"prefer-template": "error"                              // Template literals
"react/jsx-curly-brace-presence": "error"              // No unnecessary braces
"react/no-danger": "error"                              // No dangerouslySetInnerHTML
```

### Prettier Configuration (packages/config/prettier-preset.js)
```javascript
{
  printWidth: 110,
  singleQuote: false,    // Use double quotes
  trailingComma: "es5",
  semi: true,
  tabWidth: 2
}
```

### Import Order (enforced by Prettier plugin)
1. Mock files
2. Third-party modules
3. `@calcom/*` and `@ee/*` packages
4. `@lib/*`, `@components/*`, `@server/*`, `@trpc/*`
5. `~/` aliases
6. Relative imports

### File Naming
- **Components**: `PascalCase.tsx`
- **Utilities**: `camelCase.ts`
- **Unit tests**: `*.test.ts` or `*.test.tsx`
- **E2E tests**: `*.e2e.ts` or `*.e2e.tsx`
- **Types**: `types.ts` or `index.d.ts`
- **tRPC routers**: `_router.tsx`

## Testing Guidelines

### Unit Tests (Vitest)
- Config: `vitest.config.ts`
- Timeout: 500 seconds
- Coverage: V8 provider
- Run with: `yarn test` or `yarn tdd` (watch mode)

### E2E Tests (Playwright)
- Config: `playwright.config.ts`
- Location: `apps/web/playwright/`
- Projects: `@calcom/web`, `@calcom/app-store`, `@calcom/embed-core`
- Run with: `yarn e2e` or `yarn test-e2e`

Test timeouts:
- Local: 120s navigation, 240s test
- CI: 30s navigation, 60s test, 2 retries

### Test Fixtures
- Location: `apps/web/test/`
- Booking scenarios: `apps/web/test/lib/bookingScenario/`

## App Store Integration Pattern

Each integration in `packages/app-store/<app-name>/`:

```
├── _metadata.ts          # App configuration & metadata
├── package.json          # Package definition
├── DESCRIPTION.md        # User-facing documentation
├── zod.ts               # Validation schemas (also for env vars)
├── api/
│   ├── add.ts           # OAuth initiation
│   ├── callback.ts      # OAuth callback handler
│   └── index.ts         # API exports
├── lib/                 # App-specific business logic
└── static/
    └── icon.svg         # App icon
```

**Key rules**:
- No environment variables in code - define in `zod.ts` for admin configuration
- Use `AppDeclarativeHandler` pattern
- Include installation docs in README.md

## Environment Variables

### Required for Development
```bash
DATABASE_URL              # PostgreSQL connection string
NEXTAUTH_URL             # Authentication URL (http://localhost:3000)
NEXTAUTH_SECRET          # Session secret (openssl rand -base64 32)
CALENDSO_ENCRYPTION_KEY  # Encryption key (openssl rand -base64 32)
```

### Common Public Variables
```bash
NEXT_PUBLIC_WEBAPP_URL   # Main app URL
NEXT_PUBLIC_WEBSITE_URL  # Marketing site URL
NEXT_PUBLIC_IS_E2E       # E2E testing flag
```

See `.env.example` for complete list.

## PR Guidelines

1. **Before coding**: Check for existing issues/PRs
2. **Feature requests**: Wait for `🚨 needs approval` label to be removed
3. **Bug fixes**: Can start immediately
4. **Context**: Include full context in PR, not just external links
5. **Testing**: Explain how changes were validated
6. **Auto-link**: Use `Closes #XXX` or `Fixes #XXX`
7. **Keep updated**: Click "Update branch" before merge

## Common Workflows

### Adding a New Feature
1. Create feature module in `packages/features/<feature>/`
2. Add tRPC router in `packages/trpc/server/routers/`
3. Create UI components in `packages/ui/` if reusable
4. Add pages/routes in `apps/web/`
5. Write tests in respective `*.test.ts` and `*.e2e.ts` files

### Modifying Database Schema
1. Edit `packages/prisma/schema.prisma`
2. Run `yarn workspace @calcom/prisma db-migrate` (creates migration)
3. Run `yarn prisma generate` (regenerates client)
4. Update affected Zod schemas if needed

### Adding a New Integration
1. Run `yarn create-app` to scaffold
2. Implement OAuth flow in `api/`
3. Add business logic in `lib/`
4. Define validation in `zod.ts`
5. Add documentation in `DESCRIPTION.md` and `README.md`
6. Run `yarn app-store:build` to regenerate registry

## Key Files Reference

| Purpose | Location |
|---------|----------|
| Main web app entry | `apps/web/app/` |
| tRPC root router | `packages/trpc/server/routers/_app.ts` |
| Database schema | `packages/prisma/schema.prisma` |
| UI components | `packages/ui/components/` |
| Feature flags | `packages/features/flags/config.ts` |
| ESLint config | `packages/config/eslint-preset.js` |
| Prettier config | `packages/config/prettier-preset.js` |
| Tailwind config | `packages/config/tailwind-preset.js` |
| E2E tests | `apps/web/playwright/` |
| Test fixtures | `apps/web/test/` |

## Performance Tips

1. Use `turbo` cache for builds (automatic)
2. Run focused builds: `turbo run build --filter=@calcom/web`
3. Use `yarn dev` instead of `yarn dev:all` for faster starts
4. Increase Node memory if needed: `export NODE_OPTIONS="--max-old-space-size=16384"`

## Troubleshooting

### Common Issues

**E2E tests fail with browser error**:
```bash
npx playwright install
```

**Database connection issues**:
```bash
yarn dx  # Uses Docker for Postgres
```

**Type errors after schema change**:
```bash
yarn prisma generate
yarn workspace @calcom/trpc build
```

**Stale build cache**:
```bash
yarn clean  # Removes node_modules, .next, .turbo, dist
```

## Security Considerations

- Never commit `.env` files
- Use `CALENDSO_ENCRYPTION_KEY` for sensitive data
- OAuth credentials go in app store `zod.ts`, not env vars
- Enterprise features require `CALCOM_LICENSE_KEY`
- SAML configuration requires separate `SAML_DATABASE_URL`
