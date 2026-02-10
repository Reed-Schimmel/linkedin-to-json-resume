# Agent Guidelines for linkedin-to-json-resume

This repository contains a tool to convert LinkedIn export data (ZIP) into a JSON Resume format. It supports both a web interface (via Parcel) and a CLI (via ts-node).

## 1. Build, Lint, and Test Commands

### Build & Dev
- **Development Server:** `npm run develop` (starts Parcel dev server on `src/index.html`)
- **Production Build:** `npm run build` (builds `src/index.html` to `dist/`)

### CLI Usage
- **Run CLI:** `npm run cli -- <path-to-linkedin-zip> [output-directory]`
  - Example: `npm run cli -- ./data/Basic_LinkedInDataExport_01-01-2024.zip ./output`

### Testing & Linting
- **Test:** The project currently **does not have a unit test suite**. `npm test` merely runs the build command.
  - *Recommendation:* When making logic changes, verify using the CLI against a sample export if available, or create a temporary test script using `ts-node`.
- **Lint:** `npm run lint` (uses `jshint`).
  - Note: The project uses TypeScript, but the lint script targets JS. Rely on TypeScript compiler errors (`npm run build` or `npx tsc --noEmit`) for type safety.

## 2. Code Style & Conventions

### Language & Structure
- **Language:** TypeScript (`.ts`).
- **Directories:**
  - `src/js/`: Contains all logic.
    - `converter.ts`: Core logic (parsing CSVs, mapping to JSON Resume schema).
    - `main.ts`: Browser entry point.
    - `cli.ts`: CLI entry point.
  - `src/vendor/`: Third-party JS files.

### Formatting
- **Indentation:** **Inconsistent**.
  - `src/js/converter.ts` and `src/js/cli.ts` use **4 spaces**.
  - `src/js/main.ts` uses **2 spaces**.
  - *Rule:* strict adherence to the indentation of the file you are editing.
- **Quotes:**
  - Prefer **single quotes** (`'`) for imports and code strings.
  - Double quotes (`"`) used in JSON objects or specific string formatting.
- **Semicolons:** Always use semicolons at the end of statements.

### Naming Conventions
- **Classes:** PascalCase (e.g., `LinkedInToJsonResume`).
- **Functions/Methods:** camelCase (e.g., `processProfile`, `getOutput`).
- **Variables:** camelCase.
- **Interfaces:** PascalCase (e.g., `ProcessorOptions`, `Output`).
- **File Names:** kebab-case (e.g., `country-codes.ts`, `csvtoarray.ts`) or simple lowercase.

### Typing
- Use explicit interfaces for data structures (e.g., `interface Position`).
- Avoid `any` where possible, but it is currently used in legacy parts of the codebase.
- `moment` is used for date manipulation.
- **Existing Errors:** The codebase currently has many TypeScript errors (implicit `any`, module resolution). Do not refactor these unless explicitly tasked to do so. Focus on your specific task.

### Error Handling
- **CLI:** Use `console.error` and `process.exit(1)` for fatal errors.
- **Browser:** Logic should generally not crash the page; handle parsing errors gracefully where possible.

### Dependencies
- **Moment.js:** Used for all date parsing/formatting.
- **Papaparse/CSV:** Custom `CSVToArray` implementation used in `csvtoarray.ts`.
- **Zip:** `yauzl` (Node) and `isomorphic-unzip` (Browser).

## 3. Best Practices for Agents
- **No Tests:** Be extremely careful when modifying `converter.ts` as there are no regression tests. Analyze the `processors` object carefully.
- **Dual Environment:** Remember code in `converter.ts` runs in **both** Node.js (CLI) and Browser. Avoid Node-specific APIs (like `fs`) inside `converter.ts`.
- **Date Handling:** Always use `moment` with the specific input format found in the CSVs (e.g., `["YYYY-MM", "MMMM YYYY"]`).
