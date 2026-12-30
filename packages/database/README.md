# @repo/database

Central PostgreSQL schema and Prisma Client for backend packages. Keep imports from this package in Node.js server code; do not import it from web or browser components.

## Local setup

1. Create a PostgreSQL database named `taskflow` (or choose another database name).
2. Copy `.env.example` to `.env` in this package and set `DATABASE_URL` to the local connection string. Do not commit `.env`.
3. From the workspace root, run `pnpm install` and `pnpm --filter @repo/database db:generate`.
4. Create and apply the initial migration with `pnpm --filter @repo/database db:migrate -- --name init`.

The database client loads `packages/database/.env` at runtime. Prisma Client is generated into `packages/database/src/generated/prisma` before type checks and builds. The Prisma CLI loads the package-local `.env` when invoked through a pnpm workspace filter.

## Migrations and Prisma Studio

- Develop a migration: `pnpm --filter @repo/database db:migrate -- --name <migration-name>`
- Apply checked-in migrations in deployment: `pnpm --filter @repo/database db:deploy`
- Regenerate Prisma Client after schema edits: `pnpm --filter @repo/database db:generate`
- Open Prisma Studio: `pnpm --filter @repo/database db:studio` (then visit <http://localhost:5555>)

## Backend usage

The Express backend depends on this workspace package with `workspace:*` and can import the shared client:

```ts
import { prisma } from "@repo/database";

const users = await prisma.user.findMany();
```
