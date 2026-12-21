# TableTap

Web app for restaurants: guests order via QR code, the kitchen sees orders live,
owners see statistics. ITP school project, team of three.

## Structure
- `client/`: Next.js 16 (App Router), React 19, Tailwind 4
- `server/`: Express 5, TypeScript, mysql2 (no implementation yet)
- `docs/`: project documentation, features in `docs/Features.md`
- Client and server are separate pnpm projects, there is no package.json in the root.

## Commands
Always run these inside `client/` or `server/`:
- `pnpm install`
- `pnpm dev` (client only, port 3000)
- `pnpm lint` and `pnpm format:check`
- `pnpm format` (fixes formatting)
- `pnpm build` (in the server only once it contains .ts files)

## Language
- Code, file names, commits and README in English.
- Text shown in the app in German.
- Chat replies in German.

## Rules
- Only pnpm, never npm or yarn.
- Only Biome for linting and formatting, do not install ESLint or Prettier alongside it.
- Store allergies and special requests as structured data and show them prominently in the kitchen.
- Never commit secrets, they belong in `.env`.

## Code
- Write code out step by step and in order, so that everyone on the team understands it.
- Prefer `for` loops over chained `map`/`filter`/`reduce` calls or nested one-liners.
- Variables and functions in camelCase, React components and types in PascalCase.
- Prefer long, descriptive names over short ones, no abbreviations:
  `totalOrderPrice` instead of `total`, `orderIndex` instead of `i`.
- No comments. Exception: a passage that really cannot be understood without an explanation,
  e.g. the compare function in `sort`. Then one short line at most.
- Keep code structured: one task per function, keep the existing folder structure and
  the existing style.
- No `any`, TypeScript runs in strict mode.
- Prettier-like code style, formatted with Biome (`pnpm format`, settings in `biome.json`).

## SQL
- Tables and columns in snake_case, table names in the plural (`orders`, `restaurant_tables`).
- ID columns include the table name: `order_id`, not `id`.
- Keywords in uppercase, each column and each part of the query on its own line.
- Write table names out, no short aliases such as `o` or `t`.
- No `SELECT *`, always list the columns.
- Money as `DECIMAL(10, 2)`, never as `FLOAT`.
- Primary keys and foreign keys as named constraints at the end of `CREATE TABLE`
  (`pk_orders`, `fk_orders_restaurant_tables`).
- Pass values only through prepared statements (`?`), never through string concatenation.
- In TypeScript code, put the query into its own variable first, then execute it.

```sql
SELECT
  orders.order_id,
  orders.total_price,
  restaurant_tables.table_number
FROM orders
INNER JOIN restaurant_tables
  ON restaurant_tables.table_id = orders.table_id
WHERE orders.order_status = ?
ORDER BY orders.created_at ASC;
```

## Before every commit
Run all steps of the CI pipeline locally. `.github/workflows/ci.yml` is authoritative, currently:
- `client/`: `pnpm install --frozen-lockfile`, `pnpm lint`, `pnpm format:check`, `pnpm build`
- `server/`: `pnpm install --frozen-lockfile`, `pnpm lint`, `pnpm format:check`

Only commit once everything passes. If something fails, fix it and run all steps again.
Never bypass or disable checks.

## Git
- Only commit or push when explicitly told to.
- Branches: `feature/...`
- Commits and PR titles always follow this template (Conventional Commits), in English:

  `type(scope): short description (#issue-number)`

  | Type | Used for | Example |
  | :--- | :--- | :--- |
  | `feat` | new feature | `feat(server): add order route (#3)` |
  | `fix` | bug fixed | `fix(client): correct cart total calculation (#21)` |
  | `docs` | documentation only | `docs(readme): add setup guide (#14)` |
  | `refactor` | code restructured, same behavior | `refactor(server): extract order status into enum (#9)` |
  | `style` | formatting only | `style(client): format menu page` |
  | `test` | tests | `test(server): add order service tests (#9)` |
  | `chore` | maintenance, packages, configuration | `chore(client): bump dependencies` |
  | `ci` | CI pipeline | `ci: add server build step` |

- Type always in lowercase and only from this list, so `fix` instead of `bug` and `chore` instead of `core`.
- The scope is usually `client`, `server` or `readme` and may be omitted if none fits.
- Keep the description short, in the imperative (`add`, not `added`), without a trailing period.
- Include the issue number if there is an issue. Never invent a number.
- A commit contains only one coherent change.

## Pull requests
Read and follow `PR-Review.md` before you open or review a pull request, and after it is merged.

## Definition of done
`lint` and `format:check` pass in the changed projects, and `build` passes in the client as well.
