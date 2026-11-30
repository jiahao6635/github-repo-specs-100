# markjdev440/patternfly-react — Reimplementation Specification

- **Rank**: 103
- **Repository**: `markjdev440/patternfly-react`
- **URL**: https://github.com/markjdev440/patternfly-react
- **Commit / Snapshot**: `1adf8cb8244059f975f8b32d88159ef0eba17ffe` (`git_blobless`, branch `v5`)

## 1. Purpose and Scope

This repository implements the PatternFly v5 alpha React component suite as a multi-package TypeScript monorepo licensed under MIT (`LICENSE`). It solves the problem of distributing a cohesive, accessible enterprise UI design system across independently versioned npm libraries while preserving tree-shaking, dual ESM and CommonJS compatibility, and deterministic cross-package version alignment.

Core capabilities encompass:
- **Design foundations**: code-generated CSS custom property tokens (`packages/react-tokens/package.json`), PatternFly CSS class maps and class composition (`packages/react-styles/package.json`), and generated SVG React icons (`packages/react-icons/package.json`).
- **Component libraries**: core UI widgets, responsive layouts, DOM and accessibility helpers, and parallel `next` and `deprecated` API channels (`packages/react-core/package.json`), composable data tables (`packages/react-table/package.json`), Victory-based charts (`packages/react-charts/package.json`), and a Monaco code editor wrapper (`packages/react-code-editor/package.json`).
- **Build and governance tooling**: TypeScript AST import rewriting (`packages/transformer-cjs-imports/index.js`), per-component subpath packaging (`scripts/build-single-packages.js`), UMD circular-dependency enforcement (`packages/rollup.base.js`), workspace version linting (`scripts/verifyPatternflyVersions.js`), custom ESLint rules (`packages/eslint-plugin-patternfly-react/lib/index.js`), Gatsby documentation (`packages/react-docs/package.json`), and Cypress integration tests (`packages/react-integration/package.json`).

**Explicit non-goals**: no production backend HTTP service, no database persistence layer, and external PatternFly extension libraries (log viewer, catalog view, topology) reside outside this monorepo.

## 2. Tech Stack, Runtime, and Dependencies

The monorepo requires Node.js `>=18.0.0` and Yarn `>=1.6.0` (`package.json`), with Yarn workspaces paired with Lerna independent versioning (`lerna.json`). The codebase totals 2,643 filtered source files dominated by TypeScript (1,649 TSX and 298 TS files), JavaScript (67 files), and CSS (30 files). Runtime consumers provide React and React DOM `^17` or `^18` as peer dependencies; internal development targets React `^18`.

| Category | Key Packages & Versions | Manifest or Module Source | Role |
| --- | --- | --- | --- |
| Compilation | `typescript` (`^4.7.4`), `ts-patch` (`^2.1.0`), `tslib` (`^2.5.0`), Babel core & presets (`^7.21.8`) | `package.json`, `babel.config.js`, `packages/tsconfig.base.json` | Composite TS builds, custom AST transform patching, Jest transpilation |
| Monorepo & Scripts | `lerna` (`^6.4.1`), `concurrently` (`^7.6.0`), `fs-extra` (`^11.1.1`), `glob` (`^9.3.0`), `plop` (`^3.1.2`), `semver` | `package.json`, `lerna.json`, `scripts/verifyPatternflyVersions.js` | Parallel workspace tasks, codegen, scaffolding, semver validation |
| Charting | 17 `victory-*` packages (`^36.6.10`), `lodash` (`^4.17.19`), `hoist-non-react-statics` (`^3.3.0`) | `packages/react-charts/package.json` | Modular SVG data visualizations (area, bar, box plot, bullet, line, pie, scatter, stack) |
| Code Editor | `react-monaco-editor` (`^0.51.0` peer), `react-dropzone` (`14.2.3`) | `packages/react-code-editor/package.json` | Monaco editor integration with drag-and-drop file ingestion |
| Bundling | Rollup plugins (`node-resolve`, `commonjs`, `rollup-plugin-scss`, `rollup-plugin-replace`, `rollup-plugin-terser`) | `packages/rollup.base.js` | Production UMD builds and circular dependency checks |
| Testing | `jest` (`27.2.5`), `babel-jest` (`^27.2.5`), Testing Library (`jest-dom` `^5.16.5`, React `^13.4.0`, `user-event` `14.4.3`), `mutation-observer` (`^1.0.3`), Cypress | `package.json`, `jest.config.js`, `packages/testSetup.ts`, `packages/react-integration/cypress.json` | Unit, DOM, accessibility, and browser integration verification |
| Linting & Release | `eslint` (`^8.39.0`), `prettier` (`^2.8.8`), `husky` (`^4.3.0`), `lint-staged` (`^13.2.2`), `surge` (`^0.23.1`), Octokit REST (`^19.0.7`) | `package.json`, `.eslintrc.json`, `packages/eslint-plugin-patternfly-react/package.json` | Code and Markdown linting, pre-commit hooks, PR preview publishing |

## 3. Architecture, Directory Layout, and Module Structure

The workspace follows a five-layer directed acyclic architecture enforced by TypeScript composite project references (`packages/tsconfig.json` for ESM and `packages/tsconfig.cjs.json` for CommonJS) and Lerna topological orchestration:

1. **Compiler & Lint Foundation**: `transformer-cjs-imports` patches TypeScript compilation via `ts-patch`; `eslint-plugin-patternfly-react` enforces PatternFly import and SSR conventions.
2. **Generated Design Tokens, Styles, and Icons**: `react-tokens`, `react-styles`, and `react-icons` run Node generation scripts prior to TypeScript compilation to materialize token modules, CSS class maps, and SVG React components.
3. **Core Component Platform**: `react-core` (`5.0.0-alpha.98`) consumes tokens, styles, and icons to expose stable components, layouts, helpers, plus isolated `next` and `deprecated` channels.
4. **Domain Libraries**: `react-table`, `react-charts` (`7.0.0-alpha.24`), and `react-code-editor` (`5.0.0-alpha.99`, declaring explicit project references to `react-core`, `react-icons`, and `react-styles` in `packages/react-code-editor/tsconfig.json`).
5. **Documentation, Verification, and CI**: `react-docs` (Gatsby documentation and accessibility runner), `react-integration` (TypeScript demo app and Cypress suite), root build scripts, Plop generators, and generated GitHub Actions workflows.

| Subsystem | Key Grounded Files | Responsibility |
| --- | --- | --- |
| Workspace & TS Orchestration | `package.json`, `lerna.json`, `packages/tsconfig.base.json`, `packages/tsconfig.json`, `packages/tsconfig.cjs.json`, `packages/rollup.base.js` | Shared compiler flags, dual ESM and CJS project reference graphs, Rollup UMD config |
| Build & Governance Scripts | `scripts/build-single-packages.js`, `scripts/verifyPatternflyVersions.js`, `scripts/changelog.sh`, `scripts/promote.sh` | Per-component subpath `package.json` emission, semver consistency auditing, releases |
| Code Generators | `plopfile.js`, `scripts/generators/actionTypes.js`, `scripts/generators/helpers.js`, `scripts/generators/package/index.js`, `scripts/generators/patternfly-4-component/index.js` | Interactive Plop scaffolding for new workspace packages and PatternFly components |
| AST Transformer & ESLint Plugin | `packages/transformer-cjs-imports/index.js`, `packages/eslint-plugin-patternfly-react/lib/index.js`, `packages/eslint-plugin-patternfly-react/lib/config/recommended.js` | CJS import specifier rewriting and PatternFly ESLint rules |
| Design Foundations | `packages/react-tokens/scripts/generateTokens.js`, `packages/react-tokens/scripts/writeTokens.js`, `packages/react-styles/scripts/copyStyles.js`, `packages/react-styles/scripts/generateClassMaps.js`, `packages/react-styles/src/index.ts`, `packages/react-icons/scripts/generateIcons.mjs`, `packages/react-icons/scripts/writeIcons.mjs`, `packages/react-icons/scripts/icons/customIcons.js`, `packages/react-icons/src/index.ts` | Token extraction, CSS copying and class map codegen, `css` helper, SVG icon codegen |
| Core Components & Helpers | `packages/react-core/src/index.ts`, `packages/react-core/src/components/index.ts`, `packages/react-core/src/layouts/index.ts`, `packages/react-core/src/helpers/index.ts`, `packages/react-core/src/deprecated/index.ts`, `packages/react-core/src/next/index.ts`, `packages/react-core/src/styles/sizes.ts`, `packages/react-core/index.d.ts` | Primary UI catalog, 7 layout primitives, DOM and keyboard helpers, size enums, SVG typings |
| Table, Charts, Code Editor | `packages/react-table/src/index.ts`, `packages/react-table/src/components/Table/base/columns-are-equal.ts`, `packages/react-table/src/deprecated/index.ts`, `packages/react-charts/src/index.ts`, `packages/react-charts/src/components/ChartBullet/utils/chart-bullet-data.ts`, `packages/react-charts/src/typings/victory.d.ts`, `packages/react-code-editor/src/index.ts`, `packages/react-code-editor/src/components/CodeEditor/CodeEditor.tsx`, `packages/react-code-editor/src/components/CodeEditor/CodeEditorUtils.ts` | Composable table components, Victory chart wrappers and bullet data transforms, Monaco editor wrapper |
| Docs & Integration Tests | `packages/react-docs/patternfly-docs/patternfly-docs.config.js`, `packages/react-docs/patternfly-docs/patternfly-docs.routes.js`, `packages/react-docs/patternfly-a11y.config.js`, `packages/react-integration/cypress.json`, `packages/react-integration/demo-app-ts/src/Demos.ts`, `packages/react-integration/demo-app-ts/src/common/State.ts` | Gatsby documentation routing and a11y checks, TypeScript demo host and Cypress specs |
| CI Automation | `.github/generate-workflows.js`, `.github/split.js`, `.github/upload-preview.js`, `.github/release.sh`, `.github/workflows-src/pr-preview.yml`, `.github/workflows-src/release.yml` | Assembling workflow YAML from partials, Jest sharding, Surge preview upload, automated release |

## 4. Entry Points and Execution Flow

### Monorepo Build Execution Flow

Running `yarn build` (`package.json`) executes six sequential stages across the workspace:

```text
yarn build
  1. yarn clean                  -> rimraf caches + lerna parallel package clean
  2. yarn build:generate         -> lerna parallel generate (tokens, styles, icons)
  3. yarn build:esm              -> tsc --build --verbose packages/tsconfig.json
  4. yarn build:subpaths         -> lerna parallel subpaths
  5. yarn build:cjs              -> tsc --build --verbose packages/tsconfig.cjs.json
                                    (ts-patch runs transformerCJSImports before emit)
  6. yarn build:single:packages  -> lerna run build:single:packages
                                    (scripts/build-single-packages.js per config)
```

1. **Code generation (`build:generate`)**: executes `packages/react-tokens/scripts/generateTokens.js` and `packages/react-tokens/scripts/writeTokens.js` for token modules; `packages/react-styles/scripts/copyStyles.js` and `packages/react-styles/scripts/generateClassMaps.js` for stylesheet assets and class maps; and `packages/react-icons/scripts/generateIcons.mjs`, `packages/react-icons/scripts/icons/customIcons.js`, and `packages/react-icons/scripts/writeIcons.mjs` for React icon components.
2. **Dual compilation (`build:esm`, `build:cjs`)**: `packages/tsconfig.json` compiles 6 composite projects (`react-charts`, `react-code-editor`, `react-core`, `react-icons`, `react-styles`, `react-table`) into ESM modules and declaration maps; `packages/tsconfig.cjs.json` compiles the same projects using each package's `tsconfig.cjs.json` (`module: commonjs`) while `ts-patch` invokes `transformerCJSImports` (`packages/transformer-cjs-imports/index.js`).
3. **Subpath packaging & UMD**: `scripts/build-single-packages.js` processes `packages/react-core/single-packages.config.json`, `packages/react-charts/single-packages.config.json`, and `packages/react-table/single-packages.config.json` to emit per-component `package.json` entry stubs. Independently, `yarn build:umd` executes Rollup with `packages/rollup.base.js`.

### Library, Tooling, and Verification Entry Points

- **Library barrels**:
  - `packages/react-core/src/index.ts` re-exports `packages/react-core/src/components/index.ts` (`AboutModal`, `Accordion`, `ActionList`, `Alert`, `Avatar`, `BackToTop`, `Backdrop`, `BackgroundImage`, `Badge`, `Banner`, and sibling components), `packages/react-core/src/layouts/index.ts` (`Bullseye`, `Flex`, `Gallery`, `Grid`, `Level`, `Split`, `Stack`), `packages/react-core/src/helpers/index.ts`, and `BaseSizes`, `DeviceSizes` from `packages/react-core/src/styles/sizes.ts`. Alternate channels load from `packages/react-core/src/deprecated/index.ts` and `packages/react-core/src/next/index.ts`.
  - `packages/react-table/src/index.ts` re-exports `packages/react-table/src/components/index.ts` (`Table`), alongside `packages/react-table/src/deprecated/index.ts`.
  - `packages/react-charts/src/index.ts` re-exports `packages/react-charts/src/components/index.ts` (`Chart`, `ChartArea`, `ChartAxis`, `ChartBar`, `ChartBoxPlot`, `ChartBullet`, and bullet measure subcomponents).
  - `packages/react-code-editor/src/index.ts` chains through `packages/react-code-editor/src/components/index.ts` and `packages/react-code-editor/src/components/CodeEditor/index.ts` to `packages/react-code-editor/src/components/CodeEditor/CodeEditor.tsx`.
  - `packages/react-icons/src/index.ts` re-exports generated icons; `packages/react-styles/src/index.ts` exports `css`.
- **CLI and test entry points**: `packages/eslint-plugin-patternfly-react/lib/index.js` (ESLint plugin loader), `plopfile.js` (generator CLI), `scripts/verifyPatternflyVersions.js` (version check), `packages/testSetup.ts` (Jest DOM matchers), and `packages/react-integration/demo-app-ts/src/Demos.ts` (demo registry exercised by Cypress specs such as `packages/react-integration/cypress/integration/expandablesectiontruncate.ts`).

## 5. Core Data Models, Schemas, and State

### TypeScript Type Utilities, Enums, and Component Contracts

Core type definitions in `packages/react-core/src/helpers/typeUtils.ts`, `packages/react-core/src/helpers/constants.ts`, `packages/react-core/src/helpers/fileUtils.ts`, `packages/react-core/src/helpers/util.ts`, `packages/react-core/src/styles/sizes.ts`, and `packages/react-integration/demo-app-ts/src/Demos.ts` define shared prop-typing and responsive layout contracts:

```typescript
type RequiredKeys<T> = {
  [K in keyof T]-?: {} extends { [P in K]: T[K] } ? never : K;
}[keyof T];
type OptionalKeys<T> = {
  [K in keyof T]-?: {} extends { [P in K]: T[K] } ? K : never;
}[keyof T];
type PickOptional<T> = Pick<T, OptionalKeys<T>>;
type PickAndRequireOptional<T> = Required<Pick<T, OptionalKeys<T>>>;

enum ValidatedOptions { /* success, warning, error, default */ }
enum fileReaderType { text, dataURL }
enum BaseSizes { /* xs, sm, md, lg, xl, 2xl, 3xl, 4xl */ }
enum DeviceSizes { /* sm, md, lg, xl, 2xl */ }

interface Mods {
  default?: string;
  sm?: string;
  md?: string;
  lg?: string;
  xl?: string;
  '2xl'?: string;
}
```

- **Ambient module declarations**: `packages/react-core/index.d.ts` and `packages/react-integration/demo-app-ts/src/custom.d.ts` declare `module '*.svg'` exporting a default asset string. `packages/react-charts/src/typings/hoist.d.ts` and `packages/react-charts/src/typings/victory.d.ts` declare module types for `hoist-non-react-statics` and `victory-core`.
- **Integration demo state**: `DemoInterface` (`packages/react-integration/demo-app-ts/src/Demos.ts`) describes registered demo routes and components; `packages/react-integration/demo-app-ts/src/common/State.ts` encapsulates shared demo state models.

### Configuration Schemas

**Single-package subpath manifest** (`packages/react-charts/single-packages.config.json`, `packages/react-core/single-packages.config.json`, `packages/react-table/single-packages.config.json`):

```typescript
interface SinglePackagesConfig {
  packageName: string;
  modules: Array<{ name: string; type: 'esm' | 'cjs' }>;
  exclude?: string[];
}
```

Each config declares `packageName` (the scoped PatternFly npm package identifier), two module entries targeting the ESM (`esm` under `dist`, `type: "esm"`) and CommonJS (`js` under `dist`, `type: "cjs"`) build roots, and an `exclude` list omitting the `deprecated` and `next` channel root `index.js` barrels from subpath stub generation.

**TypeScript compiler profile** (`packages/tsconfig.base.json` and per-package `tsconfig.json` and `tsconfig.cjs.json`):

| Setting | Value | Invariant & Effect |
| --- | --- | --- |
| `target`, `module`, `jsx` | `es2015`, `es2015` (`commonjs` in `tsconfig.cjs.json`), `react` | Emits ES2015 syntax with classic React JSX; CJS configs override `module` and `outDir` |
| `composite`, `assumeChangesOnlyAffectDirectDependencies` | `true`, `true` | Enables incremental `tsc --build` graph compilation with separate ESM and CJS `.tsbuildinfo` files |
| `strict`, `strictNullChecks`, `isolatedModules` | `true`, `false`, `true` | Enforces strict typing without strict nullability; ensures single-file Babel transpilation compatibility |
| `importHelpers`, `sourceMap`, `declarationMap` | `true`, `true`, `true` | Shares helpers via `tslib` and emits source plus declaration maps |
| `plugins` | `[{ transform: "transformer-cjs-imports" }]` | Hooks `transformerCJSImports` into `ts-patch` builds |

### State Invariants

- **Workspace version convergence**: across all Lerna packages, every PatternFly dependency key (and tracked external dependency in `otherDeps`) must map to exactly one semver range (`scripts/verifyPatternflyVersions.js`).
- **Timer callback freshness**: `useInterval` (`packages/react-core/src/helpers/useInterval.ts`) stores the latest `callback` inside `savedCallback` ref via `useEffect`, so updating the callback never resets the active interval; setting `delay` to `null` suspends timer registration.
- **Tree-shaking metadata**: `packages/react-charts/package.json` declares `sideEffects: ["*.css", "*.scss"]`; `packages/react-code-editor/package.json` declares `sideEffects: false`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Workspace CLI Scripts (`package.json`)

| Command | Underlying Action | Purpose |
| --- | --- | --- |
| `yarn prepare` | `ts-patch install -s` | Patches TypeScript compiler to load `transformer-cjs-imports` |
| `yarn build` | `clean` -> `build:generate` -> `build:esm` -> `build:subpaths` -> `build:cjs` -> `build:single:packages` | Full monorepo artifact build |
| `yarn build:esm` | `tsc --build --verbose packages/tsconfig.json` | Incremental ESM and `.d.ts` build |
| `yarn build:cjs` | `tsc --build --verbose packages/tsconfig.cjs.json` | Incremental CommonJS build with AST import rewriting |
| `yarn build:umd` | `lerna run build:umd --parallel --stream` | Production UMD Rollup bundles (`IS_PRODUCTION`) |
| `yarn build:docs` | `yarn workspace` docs `build:docs` | Static Gatsby documentation build |
| `yarn build:integration` | `lerna run build:demo-app --stream` | Builds integration demo application |
| `yarn lint:all` | `lint:md` -> `lint:versions` -> `lint:ts` | Lints Markdown examples, workspace versions, and TS sources |
| `yarn test` | `TZ=EST LC_ALL=en_US.UTF8 jest packages` | Deterministic unit and snapshot test suite |
| `yarn test:a11y` | `lerna run test:a11y --stream` | Accessibility audit (`packages/react-docs/patternfly-a11y.config.js`) |
| `yarn test:integration` | `yarn workspace` integration `test:integration` | Runs Cypress specs (`packages/react-integration/cypress.json`) |
| `yarn start` | `yarn build` + concurrent `yarn watch` and docs `develop` | Interactive watch and docs development server |
| `yarn generate` | `yarn plop` | Launches Plop scaffolding (`plopfile.js`) |
| `yarn start:demo-app`, `yarn start:cypress` | Lerna `start:demo-app` (or `:hot`) and `cypress:open` | Local integration demo server and interactive Cypress runner |

### Standalone CLI Utilities & Exit Codes

- `scripts/build-single-packages.js --config <config-file>`: reads the target `single-packages.config.json` relative to the package root, discovers component `index.js` modules, and writes sibling `package.json` files. Exits `0` on success; logs error and exits `1` if `packageName` is missing or file generation throws.
- `scripts/verifyPatternflyVersions.js` (also invoked with `--fix` via `lint-staged` in `package.json`): audits internal PatternFly dependency alignment across Lerna packages; exits non-zero when any dependency has multiple conflicting ranges.
- `scripts/changelog.sh`, `scripts/promote.sh`, `.github/release.sh`, `.github/generate-workflows.js`, `.github/split.js`, `.github/upload-preview.js`: shell and Node automation for changelog drafting, tag promotion, workflow YAML generation, CI test splitting, and Surge preview publishing.

### Core Exported TypeScript APIs

| Symbol | Module | Signature & Contract |
| --- | --- | --- |
| `css` | `packages/react-styles/src/index.ts` | `css(...args: any): string` — flattens strings, numbers, nested arrays, and truthy object keys into a space-delimited class string |
| `getUniqueId` | `packages/react-core/src/helpers/util.ts` | `getUniqueId(prefix = 'pf'): string` — generates unique DOM IDs with prefix |
| `debounce` | `packages/react-core/src/helpers/util.ts` | `debounce(this: any, func: (...args: any[]) => any, wait: number)` — defers invocation until `wait` ms of inactivity |
| `isElementInView`, `sideElementIsOutOfView` | `packages/react-core/src/helpers/util.ts` | Bounding-rect viewport containment and horizontal overflow side detection (`SIDE`) |
| `getBreakpoint`, `getVerticalBreakpoint` | `packages/react-core/src/helpers/util.ts` | Map pixel width or height to `'default'`, `'sm'`, `'md'`, `'lg'`, `'xl'`, or `'2xl'` |
| `formatBreakpointMods`, `setBreakpointCssVars` | `packages/react-core/src/helpers/util.ts` | Translate responsive `Mods` maps into CSS module class strings or inline CSS variable objects (supporting up to `'3xl'` for CSS vars) |
| `keyHandler`, `getNextIndex`, `findTabbableElements` | `packages/react-core/src/helpers/util.ts` | Keyboard focus traversal and tabbable element discovery inside container refs |
| `getTextWidth`, `innerDimensions`, `trimLeft` | `packages/react-core/src/helpers/util.ts` | Canvas-based text measurement, content-box dimensions, and left-side ellipsis truncation |
| `capitalize`, `camelize`, `toCamel`, `pluralize`, `fillTemplate`, `preventedEvents` | `packages/react-core/src/helpers/util.ts` | String formatting, template interpolation, and event prevention maps |
| `createRenderableFavorites`, `extendItemsWithFavorite` | `packages/react-core/src/helpers/favorites.ts` | Annotate menu items with `isFavorite` and synthesize a favorites group |
| `readFile` | `packages/react-core/src/helpers/fileUtils.ts` | `readFile(fileHandle: File, type: fileReaderType): Promise<string \| ArrayBuffer \| null>` |
| `isValidDate`, `useInterval` | `packages/react-core/src/helpers/datetimeUtils.ts`, `packages/react-core/src/helpers/useInterval.ts` | Date validation predicate and declarative React interval hook |
| `ASTERISK` | `packages/react-core/src/helpers/htmlConstants.ts` | Constant `'*'` for required-field indicators |

### ESLint Plugin & Local HTTP Endpoints

- **ESLint plugin** (`packages/eslint-plugin-patternfly-react/lib/index.js`): exports config `recommended` (`packages/eslint-plugin-patternfly-react/lib/config/recommended.js`) and four rules: `import-default-name` (`packages/eslint-plugin-patternfly-react/lib/rules/import-default-name.js`), `import-tokens-icons` (`packages/eslint-plugin-patternfly-react/lib/rules/import-tokens-icons.js`), `no-anonymous-functions` (`packages/eslint-plugin-patternfly-react/lib/rules/no-anonymous-functions.js`), and `no-layout-effect`.
- **Local HTTP routes (test and documentation only)**: the integration demo app serves component test pages on `http://localhost:3000` (for example, `GET http://localhost:3000/expandable-section-truncate-demo-nav-link` asserted in `packages/react-integration/cypress/integration/expandablesectiontruncate.ts`). Static docs routes are defined in `packages/react-docs/patternfly-docs/patternfly-docs.routes.js`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. CJS Import Specifier AST Rewriting (`transformerCJSImports`)

Implemented in `packages/transformer-cjs-imports/index.js`, this TypeScript `before` transformer enables source files to import fine-grained ESM paths (avoiding barrel parsing of massive icon and token libraries) while emitting CommonJS-compatible imports during `yarn build:cjs`:

```text
function transformerCJSImports(context):
  if context.getCompilerOptions().module != 1:   # 1 = CommonJS, 5 = ESM
    return identityVisitor
  function visit(node):
    if ts.isImportDeclaration(node):
      specifier = node.moduleSpecifier.text
      if specifier matches PatternFly scoped import containing ESM output segment:
        cloned = ts.getMutableClone(node)
        rewritten = replace ESM output segment with CommonJS js output segment
        cloned.moduleSpecifier = ts.createStringLiteral(rewritten, true)
        return cloned
    return ts.visitEachChild(node, visit, context)
  return rootNode => ts.visitNode(rootNode, visit)
```

### 2. Per-Component Subpath Package Emission (`scripts/build-single-packages.js`)

`run(components, dist)` calls `generatePackages(components, dist)`, which fans out `createPackage(component, dist)` via `Promise.all`:
1. Validate `configJson.packageName`; if falsy, log error and call `process.exit(1)`.
2. Derive target file path `destFile` by replacing `index.js` with `package.json` in the component path and compute relative module pointer from package root.
3. Extract `componentName` from the parent directory segment (`pathAsArray[length - 2]`).
4. Disambiguate release channels: if path segments include `next`, format name as `${componentName.toLowerCase()}-next-${dist}`; if segments include `deprecated`, apply the deprecated channel suffix.
5. Write the generated subpath `package.json`; any rejected promise is caught in `run` and exits with code `1`.

### 3. Cross-Workspace Semver Alignment (`scripts/verifyPatternflyVersions.js`)

```text
async function verifyPatternflyVersions():
  packages = await Project.getPackages()
  patternflyDeps = {}
  for pkg in packages:
    accumulateDependencies(pkg.name, { [pkg.name]: "^" + pkg.version })
    accumulateDependencies(pkg.name, pkg.dependencies)
    accumulateDependencies(pkg.name, pkg.devDependencies)
  mismatched = entries(patternflyDeps) where keys(versions).length > 1
  for (dep, versions) in mismatched:
    failed = true
    report conflicting version buckets and owning packages
```

`accumulateDependencies(package, dependencies)` ignores nullish maps, filters keys starting with the PatternFly npm scope prefix or listed in `otherDeps`, and buckets owning package names under `patternflyDeps[dep][version]`. `setDependency(dependencies, package, version)` mutates matching dependency entries in place when auto-fixing versions.

### 4. Rollup Circular Dependency Guard (`packages/rollup.base.js`)

- `onwarn(warning)` inspects warnings with `warning.code === 'CIRCULAR_DEPENDENCY'`.
- If `warning.message.includes('d3-interpolate')`, it logs a yellow warning and leaves `exitCode` unchanged (tolerating the known third-party cycle).
- For any other cycle, it logs a red error and sets `exitCode = 1`.
- `circularFailPlugin()` registers a Rollup `buildEnd()` hook that invokes `process.exit(exitCode)` whenever `exitCode !== 0`, ensuring UMD builds fail hard on introduced internal cycles.

### 5. CSS Class Composition (`css` in `packages/react-styles/src/index.ts`)

Adapted from `classnames`, `css(...args)` iterates `args.filter(Boolean)`:
- Strings and numbers push directly onto `classes`.
- Non-empty arrays recurse via `css(...arg)` and push non-empty results.
- Plain objects iterate own properties (`Object.prototype.hasOwnProperty`) and push keys whose values are truthy.
- Returns the collected class names joined by single spaces.

### 6. DOM Measurement, Viewport Detection, and Left-Truncation (`packages/react-core/src/helpers/util.ts`)

- **Viewport & overflow**: `isElementInView(container, element, partial, strict)` returns `false` if either element is null, then compares `getBoundingClientRect()` bounds for complete or partial intersection. `sideElementIsOutOfView(container, element)` floors left and right bounds of both rectangles and returns `SIDE.BOTH` if overflowing both edges, `SIDE.LEFT` or `SIDE.RIGHT` for single-edge overflow, or `SIDE.NONE`.
- **Cross-browser Canvas text measurement (`getTextWidth`)**: calls `getComputedStyle(node)`. Because Firefox returns an empty string for `computedStyle.font` and reports percentages for `font-stretch` (which Canvas rejects), it synthesizes the CSS font shorthand manually using a `fontStretchLookupTable` mapping `'50%'` (`ultra-condensed`) through `'100%'` (`normal`) and expanded keywords before measuring via Canvas 2D `measureText`.
- **Left-side truncation (`trimLeft`)**: computes `availableWidth = innerDimensions(node).width`. When `getTextWidth(value, node) > availableWidth`, it loops stripping leading characters (`newValue = newValue.substring(1)`) while `getTextWidth('...' + newValue, node) > availableWidth`, then writes the prefixed result to `(node as HTMLInputElement).value` if present, otherwise `node.innerText`.
- **Responsive breakpoints & keyboard navigation**: `getBreakpoint(width)` and `getVerticalBreakpoint(height)` classify pixel dimensions against `globalWidthBreakpoints` and `globalHeightBreakpoints` imported from `packages/react-core/src/helpers/constants.ts`. `formatBreakpointMods` and `setBreakpointCssVars` project `Mods` definitions onto CSS module keys or CSS custom properties. `keyHandler`, `getNextIndex`, and `findTabbableElements` govern roving focus movement across menu and widget refs.

### 7. Favorites Cloning, Async File Reading, and SSR-Safe Effects

- **Favorites (`packages/react-core/src/helpers/favorites.ts`)**: `extendItemsWithFavorite(items, isGrouped, favorites)` traverses flat or grouped React element trees via `React.cloneElement` and `React.Children.map`, leaving `ApplicationLauncherSeparator` and `Divider` untouched while injecting `isFavorite: true` when an item's `props.id` equals `favoriteId` or `favorite-${favoriteId}`. `createRenderableFavorites` extracts matching items into a renderable favorites collection, optionally wiring enter-to-arrow-down behavior.
- **File reading (`packages/react-core/src/helpers/fileUtils.ts`)**: `readFile(fileHandle, type)` wraps `FileReader` in a `Promise`, wiring `onload` to `resolve(reader.result)` and `onerror` to `reject(reader.error)`, dispatching `readAsText` for `fileReaderType.text`, `readAsDataURL` for `fileReaderType.dataURL`, and rejecting with `'unknown type'` otherwise.
- **Date validation & SSR effects**: `isValidDate(date)` (`packages/react-core/src/helpers/datetimeUtils.ts`) evaluates `Boolean(date && !isNaN(date as any))`. `packages/react-core/src/helpers/useIsomorphicLayout.ts` selects `React.useLayoutEffect` when `canUseDOM` is true and falls back to `React.useEffect` during SSR.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Matrix

| Config or Env Variable | Source File | Purpose & Default |
| --- | --- | --- |
| `TZ=EST`, `LC_ALL=en_US.UTF8` | `package.json` (`test`) | Fixes timezone and locale so Jest date and snapshot tests remain deterministic |
| `--max-old-space-size=4096` | `package.json` (`lint`) | Allocates 4 GB V8 heap for ESLint across the full TSX workspace |
| `IS_PRODUCTION` | `packages/react-core/package.json` (`build:umd`) | Activates production Rollup replacement and Terser minification via `packages/rollup.base.js` |
| ESLint TS & React rules | `.eslintrc.json`, `.eslintignore`, `packages/react-docs/.eslintrc.js`, `packages/react-integration/.eslintrc.json`, `packages/react-styles/.eslintrc.json` | Enforces `no-console`, `max-classes-per-file: 1`, `no-nested-ternary`, `curly`, `eqeqeq: smart`, `import-tokens-icons`, and `no-layout-effect`; relaxes `no-anonymous-functions` in examples |
| Markdown linting | `.eslintrc-md.json` | Lints fenced JSX blocks inside `.md` documentation with `import-tokens-icons` and undefined JSX checks |
| Formatting & editor defaults | `.prettierrc`, `.editorconfig`, `.gitattributes`, `.gitignore` | Enforces consistent whitespace, line endings, and formatting |
| Pre-commit automation | `package.json` (`husky`, `lint-staged`) | Auto-fixes staged `.md` (`lint:md --fix`), JS and TS (`lint --fix`), and `.json` (`lint:versions --fix`) |
| Test environment | `jest.config.js`, `packages/testSetup.ts`, `packages/react-styles/__mocks__/styleMock.js` | Loads Testing Library matchers and stubs CSS imports under Jest |

### Error Taxonomy and Edge Cases

- **Build-time hard failures**: missing `packageName` or write errors in `scripts/build-single-packages.js` (`process.exit(1)`); non-`d3-interpolate` circular imports in `packages/rollup.base.js` (`process.exit(1)`); version drift detected by `scripts/verifyPatternflyVersions.js`.
- **Browser and SSR edge cases**: Firefox empty `computedStyle.font` and percentage `font-stretch` (`getTextWidth`); null container or target DOM nodes (`isElementInView` returns `false`); invalid `Date` objects (`isValidDate` checks `!isNaN`); unsupported `fileReaderType` values (`readFile` rejects `'unknown type'`); server-side rendering without DOM (`useIsomorphicLayout` avoids `useLayoutEffect` warnings); responsive truncation toggle visibility across viewport resizes (`packages/react-integration/cypress/integration/expandablesectiontruncate.ts` verifies toggling between `400x660` and `800x660` viewports).

### CI Workflows and Packaging Deployment

- **Workflow generation**: `.github/generate-workflows.js` compiles `.github/workflows-src/pr-preview.yml` and `.github/workflows-src/release.yml` with reusable partials (`.github/workflows-src/partials/checkout.yml`, `.github/workflows-src/partials/build.yml`, `.github/workflows-src/partials/demo_app.yml`, `.github/workflows-src/partials/test_jest.yml`, `.github/workflows-src/partials/test_integration.yml`) into `.github/workflows/pr-preview.yml` and `.github/workflows/release.yml`. Additional workflows manage project triage (`.github/workflows/add-new-issues-to-project.yml`) and extension coordination (`.github/workflows/extensions.yml`), with `.github/renovate.json` and `.github/stale.yml` governing dependency updates and stale issues.
- **Publishing**: Lerna (`lerna.json`) publishes independently versioned packages publicly to `https://registry.npmjs.org/` from branches `main` and `v5` using conventional commits (`chore(release): releasing packages [ci skip]`), orchestrated by `.github/release.sh`, `scripts/changelog.sh`, and `scripts/promote.sh`. Alpha packages (`packages/react-charts/package.json`, `packages/react-code-editor/package.json`) publish under `publishConfig.tag: "alpha"`. PR documentation previews deploy via `.github/upload-preview.js` and `surge`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands

```bash
yarn install
yarn build
yarn build:umd
yarn lint:all
yarn test
yarn test:a11y
yarn build:integration && yarn test:integration
yarn start
```

- `yarn install` automatically runs `prepare` (`ts-patch install -s`), which is mandatory before `yarn build:cjs`.
- Run `yarn generate` (`plopfile.js`) to scaffold a new package or component; run `yarn start:demo-app:hot` alongside `yarn start:cypress` for interactive browser debugging.

### Ordered Reimplementation Steps

1. **Bootstrap monorepo toolchain**: configure Yarn workspaces and scripts (`package.json`), Lerna independent publishing (`lerna.json`), shared TypeScript composite settings (`packages/tsconfig.base.json`, `packages/tsconfig.json`, `packages/tsconfig.cjs.json`), Babel (`babel.config.js`), Jest (`jest.config.js`, `packages/testSetup.ts`), and `ts-patch`.
2. **Implement compiler, build, and lint tooling**: build `transformerCJSImports` (`packages/transformer-cjs-imports/index.js`), subpath generator (`scripts/build-single-packages.js`), version auditor (`scripts/verifyPatternflyVersions.js`), Rollup UMD base with `circularFailPlugin` (`packages/rollup.base.js`), and the four-rule ESLint plugin (`packages/eslint-plugin-patternfly-react/lib/index.js`).
3. **Build code-generated foundation packages**: implement token generation (`react-tokens`), CSS copy, class map generation, and `css` (`react-styles`), plus SVG icon code generation (`react-icons`).
4. **Implement `react-core` runtime**: build helper modules (`constants`, `util`, `favorites`, `fileUtils`, `datetimeUtils`, `typeUtils`, `useInterval`, `useIsomorphicLayout`, `htmlConstants`, `sizes`), the 7 layout primitives, and stable, `next`, and `deprecated` component channels.
5. **Implement specialized libraries**: add `react-table` (`columns-are-equal.ts`, `Table`, and `deprecated`), `react-charts` (Victory wrappers, `chart-bullet-data.ts`, and ambient typings), and `react-code-editor` (`CodeEditor.tsx`, `CodeEditorUtils.ts`, dropzone and Monaco bindings).
6. **Add documentation and generators**: wire Gatsby docs config, routes, CSS, and accessibility checks (`react-docs`) plus Plop generators (`plopfile.js`, `scripts/generators/package/index.js`, `scripts/generators/patternfly-4-component/index.js`).
7. **Wire verification and CI**: build the TypeScript integration demo app (`Demos.ts`, `State.ts`), Cypress specs (`expandablesectiontruncate.ts`), and GitHub Actions workflow generation (`.github/generate-workflows.js`, `.github/split.js`, `.github/upload-preview.js`, `.github/release.sh`).

### Grounded Source Provenance

- **Root & CI**: `README.md`, `CONTRIBUTING.md`, `GETTING-STARTED.md`, `ADVANCED-USAGE-README.md`, `LICENSE`, `package.json`, `lerna.json`, `babel.config.js`, `jest.config.js`, `plopfile.js`, `.eslintrc.json`, `.eslintrc-md.json`, `.eslintignore`, `.prettierrc`, `.editorconfig`, `.gitattributes`, `.gitignore`, `.github/generate-workflows.js`, `.github/split.js`, `.github/upload-preview.js`, `.github/release.sh`, `.github/renovate.json`, `.github/stale.yml`, `.github/ISSUE_TEMPLATE/bug_report.md`, `.github/ISSUE_TEMPLATE/feature_request.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/workflows-src/pr-preview.yml`, `.github/workflows-src/release.yml`, `.github/workflows-src/partials/checkout.yml`, `.github/workflows-src/partials/build.yml`, `.github/workflows-src/partials/demo_app.yml`, `.github/workflows-src/partials/test_jest.yml`, `.github/workflows-src/partials/test_integration.yml`, `.github/workflows/pr-preview.yml`, `.github/workflows/release.yml`, `.github/workflows/add-new-issues-to-project.yml`, `.github/workflows/extensions.yml`.
- **Scripts & Generators**: `scripts/build-single-packages.js`, `scripts/verifyPatternflyVersions.js`, `scripts/changelog.sh`, `scripts/promote.sh`, `scripts/generators/actionTypes.js`, `scripts/generators/helpers.js`, `scripts/generators/package/index.js`, `scripts/generators/package/tsconfig.json`, `scripts/generators/patternfly-4-component/index.js`.
- **Shared Packages Config & Tooling**: `packages/tsconfig.json`, `packages/tsconfig.base.json`, `packages/tsconfig.cjs.json`, `packages/rollup.base.js`, `packages/testSetup.ts`, `packages/transformer-cjs-imports/package.json`, `packages/transformer-cjs-imports/index.js`, `packages/transformer-cjs-imports/CHANGELOG.md`, `packages/eslint-plugin-patternfly-react/package.json`, `packages/eslint-plugin-patternfly-react/README.md`, `packages/eslint-plugin-patternfly-react/lib/index.js`, `packages/eslint-plugin-patternfly-react/lib/config/recommended.js`, `packages/eslint-plugin-patternfly-react/lib/rules/import-default-name.js`, `packages/eslint-plugin-patternfly-react/lib/rules/import-tokens-icons.js`, `packages/eslint-plugin-patternfly-react/lib/rules/no-anonymous-functions.js`.
- **Design Foundation Packages**: `packages/react-tokens/package.json`, `packages/react-tokens/README.md`, `packages/react-tokens/CHANGELOG.md`, `packages/react-tokens/scripts/generateTokens.js`, `packages/react-tokens/scripts/writeTokens.js`, `packages/react-tokens/tests/react-tokens.test.js`, `packages/react-styles/package.json`, `packages/react-styles/README.md`, `packages/react-styles/.eslintrc.json`, `packages/react-styles/tsconfig.json`, `packages/react-styles/tsconfig.cjs.json`, `packages/react-styles/src/index.ts`, `packages/react-styles/scripts/copyStyles.js`, `packages/react-styles/scripts/generateClassMaps.js`, `packages/react-styles/__mocks__/styleMock.js`, `packages/react-icons/package.json`, `packages/react-icons/README.md`, `packages/react-icons/tsconfig.json`, `packages/react-icons/tsconfig.cjs.json`, `packages/react-icons/src/index.ts`, `packages/react-icons/scripts/generateIcons.mjs`, `packages/react-icons/scripts/writeIcons.mjs`, `packages/react-icons/scripts/icons/customIcons.js`.
- **Core & Domain Component Packages**: `packages/react-core/package.json`, `packages/react-core/README.md`, `packages/react-core/tsconfig.json`, `packages/react-core/tsconfig.cjs.json`, `packages/react-core/single-packages.config.json`, `packages/react-core/index.d.ts`, `packages/react-core/src/index.ts`, `packages/react-core/src/components/index.ts`, `packages/react-core/src/layouts/index.ts`, `packages/react-core/src/helpers/index.ts`, `packages/react-core/src/helpers/constants.ts`, `packages/react-core/src/helpers/datetimeUtils.ts`, `packages/react-core/src/helpers/favorites.ts`, `packages/react-core/src/helpers/fileUtils.ts`, `packages/react-core/src/helpers/htmlConstants.ts`, `packages/react-core/src/helpers/typeUtils.ts`, `packages/react-core/src/helpers/useInterval.ts`, `packages/react-core/src/helpers/useIsomorphicLayout.ts`, `packages/react-core/src/helpers/util.ts`, `packages/react-core/src/styles/sizes.ts`, `packages/react-core/src/deprecated/index.ts`, `packages/react-core/src/next/index.ts`, `packages/react-table/package.json`, `packages/react-table/README.md`, `packages/react-table/tsconfig.json`, `packages/react-table/tsconfig.cjs.json`, `packages/react-table/single-packages.config.json`, `packages/react-table/src/index.ts`, `packages/react-table/src/components/index.ts`, `packages/react-table/src/components/Table/base/columns-are-equal.ts`, `packages/react-table/src/deprecated/index.ts`, `packages/react-charts/package.json`, `packages/react-charts/README.md`, `packages/react-charts/tsconfig.json`, `packages/react-charts/tsconfig.cjs.json`, `packages/react-charts/single-packages.config.json`, `packages/react-charts/src/index.ts`, `packages/react-charts/src/components/index.ts`, `packages/react-charts/src/components/ChartBullet/utils/chart-bullet-data.ts`, `packages/react-charts/src/typings/hoist.d.ts`, `packages/react-charts/src/typings/victory.d.ts`, `packages/react-code-editor/package.json`, `packages/react-code-editor/README.md`, `packages/react-code-editor/tsconfig.json`, `packages/react-code-editor/tsconfig.cjs.json`, `packages/react-code-editor/src/index.ts`, `packages/react-code-editor/src/components/index.ts`, `packages/react-code-editor/src/components/CodeEditor/index.ts`, `packages/react-code-editor/src/components/CodeEditor/CodeEditor.tsx`, `packages/react-code-editor/src/components/CodeEditor/CodeEditorUtils.ts`.
- **Docs & Integration**: `packages/react-docs/package.json`, `packages/react-docs/README.md`, `packages/react-docs/.eslintrc.js`, `packages/react-docs/patternfly-a11y.config.js`, `packages/react-docs/patternfly-docs/patternfly-docs.config.js`, `packages/react-docs/patternfly-docs/patternfly-docs.css.js`, `packages/react-docs/patternfly-docs/patternfly-docs.routes.js`, `packages/react-integration/package.json`, `packages/react-integration/README.md`, `packages/react-integration/tsconfig.json`, `packages/react-integration/.eslintrc.json`, `packages/react-integration/cypress.json`, `packages/react-integration/cypress/integration/expandablesectiontruncate.ts`, `packages/react-integration/demo-app-ts/package.json`, `packages/react-integration/demo-app-ts/tsconfig.json`, `packages/react-integration/demo-app-ts/src/Demos.ts`, `packages/react-integration/demo-app-ts/src/common/State.ts`, `packages/react-integration/demo-app-ts/src/custom.d.ts`.
- **Verified Symbols**: `transformerCJSImports`, `css`, `ValidatedOptions`, `isValidDate`, `createRenderableFavorites`, `extendItemsWithFavorite`, `fileReaderType`, `readFile`, `RequiredKeys`, `OptionalKeys`, `PickOptional`, `PickAndRequireOptional`, `useInterval`, `capitalize`, `getUniqueId`, `debounce`, `isElementInView`, `sideElementIsOutOfView`, `fillTemplate`, `keyHandler`, `findTabbableElements`, `getNextIndex`, `pluralize`, `setBreakpointCssVars`, `Mods`, `formatBreakpointMods`, `getVerticalBreakpoint`, `getBreakpoint`, `camelize`, `toCamel`, `getTextWidth`, `innerDimensions`, `trimLeft`, `preventedEvents`, `BaseSizes`, `DeviceSizes`, `DemoInterface`, `circularFailPlugin`, `onwarn`, `createPackage`, `generatePackages`, `run`, `accumulateDependencies`, `setDependency`, `verifyPatternflyVersions`.