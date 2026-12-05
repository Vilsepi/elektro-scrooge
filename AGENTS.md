# Repository Guidelines

## Project Structure & Module Organization
- `src/index.ts` orchestrates price retrieval, chart rendering, and Telegram delivery. Keep orchestration logic here lean and push calculations into helpers.
- `src/datasource/` contains the Nord Pool/Vattenfall client and price types; mock or stub this layer in tests when possible.
- `src/telegram/` renders caption/image content and handles Telegram API calls. Fonts (Roboto) live at the repo root and are copied to `dist/`.
- `__tests__/unit` and `__tests__/integration` hold Jest suites; add new specs alongside related code. `dist/` is build output; avoid editing it manually.
- `__tests__/unit/datasource/responses/` contains actual responses examples from the upstream API.
- Infra-as-code lives in `Pulumi.yaml` and `Pulumi.*.yaml`; secrets templates are in `secrets.example.yml`.

## Build, Test, and Development Commands
- Install deps: `pnpm install`.
- Compile for Lambda/local run: `pnpm run build` (TypeScript -> `dist/`, copies package manifests and lockfile, installs prod-only deps into a flat `dist/node_modules`). Native build scripts are allow-listed under `allowBuilds` in `pnpm-workspace.yaml`..
- Run built artifact locally (dry run logs instead of sending Telegram): `pnpm run start`.
- Lint: `pnpm run lint` (ESLint with TypeScript/Jest configs).
- Tests: `pnpm run test:unit` for unit tests (offline, fast); `pnpm run test:integration` for integration tests (requires network, calls remote API); `pnpm test` for all suites. **AI agents should only run `pnpm run test:unit` to avoid network calls and keep tests fast.**
- Pulumi helpers: `pnpm run pulumi:preview`, `pnpm run deploy`, `pnpm run pulumi:destroy` (require configured stack and AWS creds).

## Coding Style & Naming Conventions
- TypeScript, strict mode (`tsconfig.json`) with ES2024/CommonJS output targeting Node.js 26 (see `.nvmrc`); prefer explicit types and avoid `any`.
- Two-space indentation, camelCase for variables/functions, PascalCase for classes/types.
- Keep side effects isolated; pure functions (e.g., pricing math) are easier to test.
- Follow ESLint defaults; fix warnings instead of disabling rules. Keep imports minimal and ordered logically (std libs → third-party → local).

## Testing Guidelines
- Jest is the test runner; name files `*.test.ts` or place under `__tests__/`.
- Unit tests (in `__tests__/unit/`) should cover pricing math and rendering helpers; they run completely offline and are fast. Integration tests (in `__tests__/integration/`) may hit the live remote API.
- **AI agents must only run `pnpm run test:unit`** - never run integration tests as they require network access and may be slow or flaky.
- Use `nock` to mock HTTP if you need deterministic results. Add fixtures under `__tests__` when helpful.

## Commit & Pull Request Guidelines
- Git history favors short, imperative summaries (`Remove…`, `Fix…`, `Cleanup…`). Match that tone and keep scope focused.
- Before opening a PR, run `pnpm run lint` and `pnpm run test:unit`; include results in the description. Integration tests run separately in CI.
- Describe the change, link issues, and call out infra or secret changes. Add screenshots of Telegram output/graphs when altering message formatting or visuals.
- Never commit real secrets; use `secrets.yml` (gitignored) or Pulumi `config set --secret` for sensitive values (`TELEGRAM_BOT_AUTH_TOKEN`, `TELEGRAM_CHAT_ID`).
