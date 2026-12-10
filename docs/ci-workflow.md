# Automated CI workflow

## Purpose

DevFlow uses GitHub Actions to automatically validate changes before maintainers merge them. The workflow is defined in `.github/workflows/ci.yml`.

## Trigger conditions

The workflow runs for:

- Pushes to branches matching `feature/issue-*`. This allows contributors to validate the workflow on a feature branch in their fork.
- Pull requests whose target branch is `main`.

The workflow is intentionally scoped to these events and branch patterns.

## CI architecture

```mermaid
flowchart TD
    A[Feature branch push] --> C[GitHub Actions]
    B[Pull request to main] --> C
    C --> D[Checkout source]
    D --> E[Set up Node.js 20]
    E --> F[Restore npm cache]
    F --> G[Install npm workspaces]
    G --> H[Backend syntax check]
    H --> I[Backend API tests]
    I --> J[Build React client]
    J --> K{Checks successful?}
    K -->|Yes| L[Green CI result]
    K -->|No| M[Failed run and logs]
```

## Workflow steps

1. **Checkout:** fetches the source revision being validated using `actions/checkout@v4`.
2. **Node setup:** configures Node.js 20 using `actions/setup-node@v4`.
3. **npm cache:** restores npm's package-download cache from `~/.npm`.
4. **Dependency installation:** runs `npm install --no-audit --no-fund` at the repository root. npm installs the root workspace and the `client` and `server` workspaces.
5. **Backend syntax check:** runs `npm run check -w server`. The current server script invokes `node --check src/server.js`.
6. **Backend tests:** runs `npm run test -w server`, which uses Node's built-in test runner.
7. **Frontend build:** runs `npm run build -w client`, which invokes the Vite production build.

Any non-zero command exit code fails the job. Developers can inspect the failed step's logs in the Actions run.

## Backend smoke tests

`server/test/app.test.js` covers three basic HTTP behaviors:

- `GET /` returns HTTP 200 and the expected welcome message.
- `GET /api/health` returns HTTP 200, a healthy status, a parseable timestamp, and numeric uptime.
- An unknown route returns HTTP 404 and a structured error message.

The test imports the Express app and starts it on port `0`, allowing the operating system to select an available port. The test server is closed after the suite. These tests do not require a live database.

## Dependency caching and lockfile

The workflow caches only npm's download cache (`~/.npm`), not `node_modules` or generated build output. The cache key includes the operating system, Node.js major version, and hashes of the root, client, and server package manifests. A restore prefix allows npm to reuse compatible downloaded packages after manifest changes.

At the time this workflow was added, the repository did not have a committed root npm lockfile, so the workflow uses `npm install`. If maintainers add and commit a root `package-lock.json`, consider switching to `npm ci` and keying the cache against the lockfile.

## Run checks locally

Run these commands from the repository root:

```bash
npm install --no-audit --no-fund
npm run check -w server
npm run test -w server
npm run build -w client
```

## Security and reliability

- The workflow grants only `contents: read` permission.
- No application secrets are required for these checks.
- The job has a 15-minute timeout.
- Concurrency cancels an older run for the same pull request or ref when a newer commit is pushed.
- Tests use an ephemeral local HTTP port.

## Validation status

The contributor ran the following checks locally:

- Backend syntax check: passed.
- Backend tests: 3 passed, 0 failed.
- React production build: passed.

These local results are separate from GitHub-hosted Actions. The remote workflow must be confirmed in the repository's Actions tab before reporting that hosted CI passed.

## Related report

See [CI Implementation Report](ci-implementation-report.md) for the problem statement, architecture diagram, test coverage, design decisions, scope, and completion checklist.
