# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a monorepo for three products: **Highcharts** (charting library), **Dashboards** (layout product), and **Grid** (data grid, lite and pro variants). All source is TypeScript in `ts/`, compiled to `js/` for distribution. The build system is Gulp 5 with Webpack for bundling.

## Commands

### Build
```bash
npm run build            # Full Highcharts dist build (npx gulp dist)
npm run dcode            # Compile Dashboards TypeScript → JS
npm run gcode            # Compile Grid TypeScript → JS
npx gulp scripts         # Compile Highcharts TypeScript → JS only (faster than full dist)
npx gulp scripts --dts   # Compile + generate type declarations
```

### Lint
```bash
npm run lint             # ESLint on ts/ directory
npm run dlint            # ESLint on Dashboards source
npm run glint            # ESLint on Grid source
npm run lint-docs        # cspell spell-check on docs/**/*.md
npm run dlintcss         # Stylelint on css/dashboards/*.css
```

### Test
```bash
npm test                         # All Playwright tests (highcharts, dashboards, grid, qunit)
npm run test:pw                  # Highcharts Playwright tests only
npm run test:pw:dashboards       # Dashboards Playwright tests only
npm run test:pw:qunit            # QUnit tests in browser
npm run test-node                # Node.js unit tests (tsx runner, no browser)
npm run test:precommit           # Subset for pre-commit checks
```

**Running a single Playwright test file:**
```bash
npx playwright test tests/highcharts/chart/chart.spec.ts --project=highcharts
```

**Running a single Playwright test by name:**
```bash
npx playwright test --project=highcharts --grep "test name here"
```

**Node unit tests** live in `test/ts-node-unit-tests/tests/`. They run against compiled JS, so run `npx gulp scripts` first if source has changed.

## Architecture

### Multi-Product Source Layout

```
ts/
  Core/           # Chart engine: axes, rendering, series base, utilities
  Series/         # 75+ chart type implementations (one dir per type)
  Extensions/     # Optional modules: Annotations, Boost, Drilldown, Exporting, etc.
  Accessibility/  # A11y / ARIA support
  Stock/          # Stock/financial chart features
  Maps/           # GeoJSON mapping
  Gantt/          # Gantt chart
  Data/           # Data loading and transformation
  Dashboards/     # Dashboards product
  Grid/           # Grid product (lite and pro)
  Shared/         # Shared type definitions across products
  masters/        # Bundle entry points for Highcharts product
  masters-dashboards/  # Bundle entry points for Dashboards
  masters-grid/   # Bundle entry points for Grid
```

Each series type follows the same directory structure, e.g. `Series/Column/` contains `ColumnSeries.ts`, `ColumnPoint.ts`, `ColumnSeriesOptions.ts`, `ColumnSeriesDefaults.ts`, and `ColumnMetricsObject.ts`.

### Test Layout

```
tests/            # Playwright tests (primary)
  highcharts/     # Highcharts browser tests (grouped by feature)
  dashboards/     # Dashboards tests
  grid/           # Grid tests
  qunit/          # Legacy QUnit tests wrapped in Playwright
  visual/         # Visual regression tests
test/             # Legacy infrastructure (Karma, Cypress, ts-node unit tests)
  ts-node-unit-tests/tests/  # Node.js unit tests (no browser required)
```

## Key Conventions

### TypeScript Patterns

**Class + namespace for types** — types that belong to one class go in a same-name namespace in the same file:
```ts
class MyClass {
    private myProperty?: MyClass.MyType;
    public myFunction(arg: MyClass.MyType) { /* ... */ }
}
namespace MyClass {
    export interface MyType { /* ... */ }
}
export default MyClass;
```

**Multi-file types** — if an interface is extended by multiple files, it goes in a standalone `*.d.ts` file (e.g. `Core/Series/SeriesBase.d.ts`).

**No `any`** — use `unknown` with type narrowing. Avoid `as` type casts; use narrowing patterns instead.

**Parentheses around type expressions**: `Array<(number|null|string)>`, `(MyClass&AnyRecord)`, `(A extends B ? C : D)`.

### Import Style

Separate type imports from value imports. Destructure utility namespaces immediately after import:
```ts
import type ColumnSeriesOptions from './ColumnSeriesOptions';   // type-only
import A from '../../Core/Animation/AnimationUtilities.js';      // value import
const { animObject } = A;
import U from '../../Core/Utilities.js';
const { clamp, defined, extend, merge, pick } = U;
```

Common namespace aliases: `U` = `Utilities.js`, `H` = `Globals.js`, `A` = `AnimationUtilities.js`.

### Code Style

- **Alphabetical ordering** of class properties, methods, imports, and interface members.
- ES6+ features throughout (arrow functions, classes, `const`/`let`, destructuring, spread, `for...of`).
- Single quotes for strings.
- No `console` or `debugger` in committed code.

### Dual Documentation

TypeScript types and JSDoc doclets are maintained in parallel — the official API docs and `.d.ts` declarations are generated from JSDoc, not from TypeScript types. Public interfaces must be documented twice: once in TypeScript and once in JSDoc `@apioption`/`@optionparent` doclets. See `ts/DOCLETS.md` for doclet rules.

### JSDoc Doclet Rules (summary)
- `@internal` or `@private` should be first or last in a doclet.
- `@apioption` and `@optionparent` must come last (except `@private`).
- All non-basic types must start with `Highcharts.` and be declared with `@callback`, `@class`, `@interface`, or `@type`.

## Product-Specific Commands

| Task | Highcharts | Dashboards | Grid |
|---|---|---|---|
| Compile TS | `npx gulp scripts` | `npm run dcode` | `npm run gcode` |
| Full build | `npm run build` | `npm run dbuild` | *(gulp dist --product Grid)* |
| Lint | `npm run lint` | `npm run dlint` | `npm run glint` |
| Test | `npm run test:pw` | `npm run test:pw:dashboards` | `npm run gtest` |
| API docs | `npm run api` | `npm run dapi` | `npm run gapi` |
