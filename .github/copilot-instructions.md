# Copilot Instructions for exponential-backoff

## Repository Overview

`exponential-backoff` is a small, focused TypeScript library (published to npm as `exponential-backoff`) that exposes a single `backOff<T>` function for retrying async operations with configurable exponential delay, jitter, and retry logic. The library is distributed as compiled CommonJS (`dist/`) targeting ES5.

## Project Structure

```
src/
  backoff.ts              # Public API — exports backOff<T> and re-exports types
  backoff.spec.ts         # Integration-level tests for backOff()
  options.ts              # BackoffOptions / IBackOffOptions types + getSanitizedOptions()
  delay/
    delay.interface.ts    # IDelay interface
    delay.base.ts         # Abstract Delay class (computes jittered delay, applies setTimeout)
    delay.factory.ts      # DelayFactory — picks AlwaysDelay or SkipFirstDelay
    always/
      always.delay.ts     # AlwaysDelay — delays every attempt (delayFirstAttempt: true)
      always.delay.spec.ts
    skip-first/
      skip-first.delay.ts # SkipFirstDelay — skips delay on attempt 0 (default)
  jitter/
    jitter.factory.ts     # JitterFactory — returns fullJitter or noJitter function
    full/
      full.jitter.ts      # fullJitter — Math.random() * delay, rounded
      full.jitter.spec.ts
    no/
      no.jitter.ts        # noJitter — identity function
      no.jitter.spec.ts
doc/
  migration-guide.md      # Breaking changes across major versions
.github/
  workflows/
    ci.yml                # CI: runs on PRs and pushes to master; runs build + test
    cd.yml                # CD: publishes to npm on v* tags
    dependency-review.yml # Dependency vulnerability review on PRs
```

## Key Design Decisions

- **Single public export**: `backOff<T>(request, options?)` in `src/backoff.ts`. All other classes/functions are internal.
- **Delay strategy pattern**: `SkipFirstDelay` (default) vs `AlwaysDelay` are selected by `DelayFactory` based on `delayFirstAttempt`. Both extend the abstract `Delay` base class.
- **Jitter is a pure function**: `Jitter = (delay: number) => number`. The factory returns either `fullJitter` or `noJitter`.
- **Delay formula**: `startingDelay * timeMultiple ^ attempt`, capped at `maxDelay`. `SkipFirstDelay` uses `attempt - 1` as the exponent so the first retry delay equals `startingDelay`.
- **retry callback**: Called after every failure with `(error, upcomingAttemptNumber)`. Can return a `boolean` or `Promise<boolean>`.
- **numOfAttempts** is clamped to a minimum of `1` in `getSanitizedOptions`.

## Default Option Values

| Option               | Default     |
|----------------------|-------------|
| `delayFirstAttempt`  | `false`     |
| `jitter`             | `"none"`    |
| `maxDelay`           | `Infinity`  |
| `numOfAttempts`      | `10`        |
| `retry`              | `() => true`|
| `startingDelay`      | `100` ms    |
| `timeMultiple`       | `2`         |

## Development Workflow

### Prerequisites
- Node.js version is pinned in `.nvmrc` (currently `24`). Use `nvm use` or match this version.
- Install dependencies: `npm ci`

### Build
```sh
npm run build   # runs tsc, outputs to dist/
```
TypeScript compiles `src/**/*.ts` (excluding `*.spec.ts`) to `dist/` targeting ES5 CommonJS with source maps and declaration files.

### Test
```sh
npm test        # runs jest
npm run test:watch  # jest in watch mode
```
Tests use `ts-jest` and match `**/*.spec.ts` files. Test files live alongside the source files they cover. Use `jest.useFakeTimers()` for delay-related tests.

### Linting / Formatting
- `prettier` is configured via `lint-staged` to auto-format `*.{ts,json,md}` on commit.
- There is no standalone lint script. Prettier formatting is enforced pre-commit via husky.
- When editing TypeScript, ensure `noUnusedLocals` is respected — the compiler rejects unused locals.

## Coding Conventions

- **TypeScript strict**: `strictNullChecks` is enabled; handle `null`/`undefined` explicitly.
- **No unused locals**: TypeScript will error on unused variables — don't leave any.
- **Interfaces prefixed with `I`**: e.g., `IBackOffOptions`, `IDelay`, `IBackOffOptions`.
- **Factory functions in separate files**: `DelayFactory` in `delay.factory.ts`, `JitterFactory` in `jitter.factory.ts`.
- **Abstract base class for shared logic**: The `Delay` base class holds the core delay computation; subclasses only override what differs.
- **Spec files co-located**: Every `foo.ts` has a `foo.spec.ts` beside it (except `delay.base.ts`, which is covered via subclass tests).
- **No external runtime dependencies**: The library has zero production dependencies. Keep it that way.
- **`describe`/`it` structure in tests**: Use descriptive `it` strings that read as natural sentences; use backtick template literals for multi-line descriptions.

## CI/CD

- **CI** (`.github/workflows/ci.yml`): Triggered on PRs to `master` and pushes to `master`. Steps: checkout → setup-node (from `.nvmrc`) → `npm ci` → `npm run build` → `npm test`.
- **CD** (`.github/workflows/cd.yml`): Triggered on `v*` tags. Same build/test steps, then `npm publish --provenance --access public`. Requires the `CD` environment secret for npm authentication.
- **Branch**: The main branch is `master`.
- All workflow actions are pinned to exact commit SHAs for security.

## Known Patterns and Gotchas

- `backOff` applies delay **before** calling the request on each attempt. The first attempt is undelayed by default because `SkipFirstDelay.apply()` returns immediately when `attempt === 0`.
- The `retry` callback receives the **upcoming** attempt number (1-indexed after the first failure), not the current attempt count.
- When `numOfAttempts < 1` is passed, it is silently clamped to `1` — never zero attempts.
- The `"Something went wrong."` error at the bottom of `BackOff.execute()` is a safety net that should never be reached in practice.
- Adding a new jitter strategy requires: (1) a file in `src/jitter/<name>/`, (2) a new case in `JitterFactory`, (3) a new literal in `JitterType` union in `options.ts`.
- Adding a new delay strategy requires: (1) a class extending `Delay` in `src/delay/<name>/`, (2) a new condition in `DelayFactory`, (3) a new option if needed.

## Errors Encountered During Onboarding

None — the repository is straightforward, self-contained, and has no setup scripts beyond `npm ci`.
