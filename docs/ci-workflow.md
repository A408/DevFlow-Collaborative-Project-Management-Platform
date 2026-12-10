# Automated CI workflow

DevFlow runs GitHub Actions CI for pull requests targeting `main`.

## What CI checks

The workflow is defined in `.github/workflows/ci.yml` and runs on an Ubuntu runner with Node.js 20.

1. Checks out the pull request revision.
2. Restores the npm download cache.
3. Installs the root npm workspace and the `client` and `server` workspace dependencies.
4. Runs the server JavaScript syntax check (`npm run check -w server`).
5. Runs the server test suite (`npm run test -w server`).
6. Builds the React client (`npm run build -w client`).

A failed step fails the CI job and is visible in the pull request's Checks tab.

## Dependency caching

The workflow caches only npm's download cache (`~/.npm`), not `node_modules` or generated build output. Its cache key includes the operating system, Node.js major version, and hashes of the root, client, and server package manifests. A restore prefix allows npm to reuse compatible downloaded packages after a manifest change while npm still resolves and validates the workspace dependencies during installation.

The repository currently has no committed npm lockfile, so CI uses `npm install`. When a reviewed root `package-lock.json` is introduced, the workflow can switch to `npm ci` and key caching directly to that lockfile.

## Run the same checks locally

From the repository root:

```bash
npm install
npm run check -w server
npm run test -w server
npm run build -w client
```

The API smoke tests use Node's built-in test runner and an ephemeral local HTTP port. They do not require PostgreSQL credentials or a running database.

## Security and maintenance

- The workflow grants only read access to repository contents.
- No application secrets or environment files are required by these checks.
- Concurrency cancels an older run for the same pull request when a newer commit is pushed.
- Keep the Node.js version aligned with the version documented in the project README.
