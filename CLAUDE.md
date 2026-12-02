# CLAUDE.md

## Project Overview

`@smashsend/node` — the official TypeScript/Node.js SDK for the SMASHSEND email API (contacts, emails, events, forms, broadcasts, webhooks, domains, API keys). Published to npm as a dual CJS/ESM package.

## Tech Stack

- **Language**: TypeScript 5 (`strict`), target ES2019, Node >= 16 (CI runs 18.x and 20.x)
- **HTTP**: `cross-fetch` (the only HTTP dependency, wrapped by `HttpClient`)
- **Optional React emails**: `@react-email/render`, lazy-loaded via dynamic `import()`; `react` is an optional peer dependency
- **Build**: `tsc` (CJS → `dist/`) + Rollup with terser (ESM → `dist/index.mjs`)
- **Tests**: Jest + ts-jest
- **Lint/format**: ESLint (`@typescript-eslint`) + Prettier
- **Release**: semantic-release driven by Conventional Commits (`.releaserc`, `.github/workflows/release.yml`)

## Key Commands

```bash
npm install
npm run build        # clean + CJS (tsc) + ESM (tsc + rollup)
npm test             # jest (with coverage)
npx jest src/__tests__/forms.test.ts   # single test file
npm run lint         # eslint src/**/*.{ts,tsx}
npm run lint:fix
npm run format       # prettier --write
npm run build:watch
```

CI (`.github/workflows/ci.yml`) runs `npm ci && npm run lint && npm run build && npm test`. There is no dev server — this is a library; see `examples/` for usage.

## Architecture

```
src/
  index.ts            # SmashSend client class + ALL public type/enum/error exports
  api/                # One class per API resource (Contacts, Emails, Forms, Broadcasts, ...)
  interfaces/         # Request/response types: types.ts (shared, large) + per-resource files
                      # for newer resources (forms.ts, broadcasts.ts, events.ts)
  utils/http-client.ts  # HttpClient: auth header, /{apiVersion} prefixing, retries w/ backoff,
                        # timeout, debug logging, maps HTTP errors → typed errors
  utils/date-utils.ts   # safeToISOString for date normalization
  errors.ts           # SmashSendError, APIError, AuthenticationError, NetworkError,
                      # RateLimitError, TimeoutError (this is the one actually imported)
  constants.ts        # VERSION string sent in User-Agent
  __tests__/          # Jest tests, one per resource (*.test.ts)
examples/             # Usage samples (JS/TS, Express, Next.js, React email) — not built or tested
```

Flow: `new SmashSend(apiKey, options)` → builds one `HttpClient` → injects it into each resource class, exposed as readonly properties (`smashsend.contacts`, `smashsend.broadcasts`, ...).

## Code Conventions

- **Resource classes**: `export class Foo { constructor(private httpClient: HttpClient) }`; each method is a thin `async` wrapper calling `this.httpClient.get/post/put/patch/delete<ResponseType>(path, ...)`. Paths are written without the version prefix (e.g. `'/broadcasts'`) — `HttpClient` adds `/v1`.
- Encode path params with `encodeURIComponent(id)`. Query params go in `{ params }`.
- Every public method gets a JSDoc comment, ideally with an ```` ```typescript ```` `@example`.
- **Adding a new resource**: create `src/api/<name>.ts`, types in `src/interfaces/<name>.ts`, register it as a readonly property in `SmashSend` (`src/index.ts`), export its types from `src/index.ts`, add `src/__tests__/<name>.test.ts`, and document it in `README.md` (+ an example in `examples/`).
- Public enums are prefixed `Smashsend*` (e.g. `SmashsendContactStatus`); option/response types use `<Thing>CreateOptions`, `<Thing>ListOptions`, `<Thing>Response` naming.
- **Tests** mock the HTTP layer: `jest.mock('../utils/http-client')`, grab `MockedHttpClient.mock.instances[0]`, then assert the exact path/payload passed to `get`/`post`/etc. Follow `src/__tests__/broadcasts.test.ts`.
- Throw the typed errors from `src/errors.ts` (with `{ code, statusCode, requestId }`), not plain `Error`.
- Prettier: single quotes, semicolons, 2-space indent, 100 char width, ES5 trailing commas. `any` is allowed; unused args must be prefixed with `_`.
- Commits follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:` ...) — they drive semantic-release versioning.
- Keep runtime dependencies minimal; don't make `react`/`@types/react` required for consumers (use the `ReactElementLike` type instead).

## Key Files

- `src/index.ts` — client entry point and the public export surface (new types must be exported here)
- `src/utils/http-client.ts` — all networking, retry, timeout and error-mapping logic
- `src/interfaces/types.ts` — core shared types and enums
- `src/api/emails.ts` — send emails, incl. React email lazy rendering; `src/api/transactional.ts` for templated/transactional sends
- `src/api/contacts.ts` — contacts, batch create, custom properties
- `src/errors.ts` — error hierarchy
- `src/constants.ts` — `VERSION`; **not** bumped by semantic-release, must be updated by hand on release
- `rollup.config.js`, `tsconfig.json`, `jest.config.js`, `.eslintrc.json`, `.prettierrc`
- `README.md` — user-facing API docs; update for any public API change

## Gotchas

- `src/errors/index.ts` is a stale duplicate; `'../errors'` resolves to `src/errors.ts`. Edit `src/errors.ts`.
- `tsconfig.json` excludes `*.test.ts`; tests are compiled by ts-jest only.
- `test-validation.js` at the root is a manual type smoke check against `./dist` (run after `npm run build`), not part of `npm test`.
