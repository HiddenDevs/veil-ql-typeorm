# veil-ql-typeorm

veil-ql-typeorm is a TypeScript library that applies validated Veil-QL filters and sorting to TypeORM `SelectQueryBuilder` instances. It does not execute queries or make joins. The npm package is `@hiddendevs/veil-ql-typeorm`. It depends on `@hiddendevs/veil-ql` and `typeorm` 0.3.x as peer dependencies.

## Commands

Use Node.js 22.12 or later. Reason: CommonJS `require()` of the package uses the synchronous ESM loader of Node.js 22.12.

| Task | Command |
|---|---|
| Install | `npm ci` |
| Build into `dist/` | `npm run build` |
| Type check | `npm run typecheck` |
| Test | `npm test` |
| Lint | `npm run lint` |
| Format check | `npm run format:check` |

- `npm test` builds first. Reason: `tests/package-exports.test.ts` does a test of `import` and `require()` on the built files in `dist/`.
- The tests execute query builders against an in-memory SQLite database (`sql.js`). No test runs against PostgreSQL or MySQL servers. For a change to `src/dialects/postgresql-dialect.ts` or `src/dialects/mysql-dialect.ts`, add a unit test of the generated SQL and tell the user that no live database checked it.
- Before you tell the user that a change is complete, run `npm run lint`, `npm run typecheck`, `npm run format:check` and `npm test`. CI runs lint, typecheck and test on Node.js 22, 24 and 26. CI does not run `format:check`.

## Conventions

- Bind each query value as a parameter through `ParameterBag`. Do not interpolate a value into SQL. Reason: the README promises that values are bound, not interpolated.
- Validate and compile the full query before you change the builder. Reason: the README promises that a failure leaves the builder unchanged.
- Keep `src/compiler/` free of TypeORM imports and of imports of concrete dialects. The compiler uses only the `SqlDialect` interface. TypeORM code goes in `src/adapter/`.
- Put each SQL dialect in its own file in `src/dialects/`. Put public types in the `types.ts` file of their module.
- Export each new public symbol from `src/index.ts`. The package exports only this file. Do not export compiler internals.
- Use the error codes of `AdapterError` in `src/errors.ts` for translation and configuration errors. Let Veil-QL `QueryError` errors pass through unchanged.
- When you change public behavior, update `README.md` in the same change.
- Do not run `npm publish`. Reason: `.github/workflows/publish.yml` publishes with provenance when a maintainer publishes a GitHub release.
