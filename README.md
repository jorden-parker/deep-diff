# deep-diff

A local desktop app (Electron, React and Vite) for visual regression testing. It compares two git refs of a web app route by route, with mocked API responses so the pages render the same data each time. It is for developers who want to see what a branch changes on screen before merging.

## Requirements

- Node.js 24.14.1 (pinned in `.node-version`; `scripts/ensure-node.sh` uses `fnm` to select it if `fnm` is installed)
- pnpm 10.28.2 (the `packageManager` field; the lockfile is `pnpm-lock.yaml`)
- git
- A target repository with a `dev` or `start` script in its `package.json`

## Install

```sh
git clone https://github.com/jorden-parker/deep-diff.git
cd deep-diff
pnpm install
```

## Run

```sh
pnpm run dev
```

This starts the Vite renderer on port 5180 and launches Electron against it. To run a production build instead:

```sh
pnpm run build
pnpm start
```

## Usage

- Pick a workspace folder of local git repositories, or fetch a GitHub organisation's repositories.
- Choose a repository and two refs: branches, or the working tree.
- Deep Diff scans the repository for frontend routes and API endpoints. It also records the JSON requests the app makes while running.
- Turn mocks on or off per endpoint and edit their responses in a mock profile. Changes apply to a running preview without a restart.
- Run a comparison. Each ref is served from a temporary git worktree, every detected route is captured on both, and the app shows the pixel diff per route.
- Server and page console output is saved per run and shown in the app's log drawer.

See `docs/` for how API capture (`mock-capture.md`) and repo overlays (`repo-overlays.md`) work.

## Development

```sh
pnpm run typecheck       # renderer and Electron main process
pnpm run lint            # eslint
pnpm run format:check    # prettier
pnpm run build           # typecheck, Vite build, Electron build
pnpm run setup:fixtures  # restore the git fixtures used by the tests
pnpm run test:e2e        # Cypress, headless, against a Vite dev server on port 5174
```

There is no unit test runner. The `test:*` scripts in `package.json` (for example `test:ipc`, `test:scan-calls`, `test:sidecar-mocks`) drive the built `dist-electron/` modules, so run `pnpm run build:electron` first. Several also need `pnpm run setup:fixtures`.

## Configuration

All optional. Set them in the environment before starting the app.

- `GITHUB_TOKEN`, `GH_TOKEN`: token for fetching GitHub repositories. If neither is set, the app falls back to `gh auth token`.
- `DEEP_DIFF_OVERLAY_ROOT`: where repo overlay files are stored.
- `DEEP_DIFF_STATE_FILE`: where app state is saved.
- `DEEP_DIFF_LOG_DIR`: where run logs are written.
- `DEEP_DIFF_WORKSPACE`: workspace folder to open at startup.
- `DEEP_DIFF_E2E_PORT`: port for the e2e Vite server (default 5174).
