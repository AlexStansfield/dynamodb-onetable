# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

DynamoDB OneTable is a TypeScript/JavaScript library providing a schema-driven API for DynamoDB single-table designs. It uses AWS SDK v3 and outputs dual ESM/CommonJS builds.

## Commands

```bash
# Build (ESM + CJS)
npm run build

# Test (requires Java 11+ for DynamoDB local on port 4567)
npm test                          # all tests
npx jest test/crud.ts             # single test file
npx jest -t "Create Table"       # single test by name

# Lint & Format
npm run lint
npm run lint-fix
npm run format
```

## Architecture

All source is in `src/` as `.js` files with separate `.d.ts` type definitions:

- **Table.js** — Main entry point. Manages DynamoDB connection, schema registration, model creation, and table-level operations (batch, transact, scan).
- **Model.js** — Entity model class. Handles CRUD operations (`create`, `get`, `update`, `remove`, `find`, `scan`), field validation, type coercion, value templates, and expression parameter building.
- **Expression.js** — Builds DynamoDB expressions (KeyConditionExpression, FilterExpression, UpdateExpression, ConditionExpression) from high-level query params.
- **Schema.js** — Parses and validates OneTable schema definitions. Resolves field types, indexes, nested schemas, and model inheritance.
- **Dynamo.js** — Wrapper over AWS SDK v3 DynamoDBClient providing a convenience API.
- **Metrics.js** — Operation metrics collection using `custom-metrics`.
- **UID.js** — ID generation (ULID, UUID, short random UID).
- **Error.js** — `OneTableError` (runtime) and `OneTableArgError` (invalid config).

## Testing

Tests live in `test/` with schemas in `test/schemas/`. DynamoDB local is automatically started/stopped via Jest global setup/teardown (`test/utils/setup.ts`, `test/utils/teardown.ts`). Shared test helpers and client initialization are in `test/utils/init.ts`.

## Code Style

- 4-space indentation, single quotes, no semicolons
- No bracket spacing in objects: `{foo: 'bar'}`
- Print width: 120 characters
- ESLint flat config (`eslint.config.mjs`) + Prettier (`.prettierrc`)
