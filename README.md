# Arc DB Browser

A desktop app for looking at and editing databases. It can connect to SQLite, PostgreSQL, Microsoft SQL Server and Valkey/Redis all from one place, so you don't need a different program for each one.

![Arc DB Browser main window](docs/screenshots/main-window.png)

## Why I made it

I got tired of not having an all-in-one database tool. My projects use a few different kinds of databases, and to see all of them I had to keep 3 or 4 different database tools around, each working its own way. So I made one app that can open all of them.

## Features

### Connections
- Connect to SQLite (pick a `.db` file), PostgreSQL, SQL Server and Valkey/Redis
- Test a connection before you save it
- Save your connections and manage them
- Reload a SQLite file if something else changed it

### Viewing and editing data
- See all the tables and views in a database
- View table data in a grid you can sort and filter, with a JSON preview for rows
- See a table's columns and types
- Add, edit and delete rows right from the grid
- For Valkey/Redis, search keys by pattern (like `user:*`) and see their values and TTL

### Queries
- Write and run SQL (Ctrl+Enter to run), and see the results with the row count and how long it took

### Schema migration
- Compare two databases and make a plan to add the missing tables and columns to the target
- Dry run to see what would change before running it
- Option to fully sync the schema, which also drops tables on the target that aren't in the source
- Option to make a backup first (a copy of the file for SQLite, or `pg_dump` for PostgreSQL), and restore SQLite backups
- You have to type a confirmation before it applies anything so you can't do it by accident

### Git / GitHub
- Open a local repo and see the branch, changed files, recent commits and branches
- Stage, unstage, commit, see diffs, pull, fetch, push and sync
- Make branches and pull requests (uses the GitHub CLI if you have it, otherwise it gives you a link to make it in the browser)

### Other
- Checks for updates and installs them from GitHub Releases
- Installers for Windows, macOS and Linux

The JSON Lab, API Console and Task Runner tabs are placeholders for tools I haven't built yet.

## Screenshots

| Table data | Query editor |
| --- | --- |
| ![Table data view](docs/screenshots/table-view.png) | ![Query editor](docs/screenshots/query-editor.png) |

| Schema migration | Git / GitHub |
| --- | --- |
| ![Schema migration](docs/screenshots/schema-migration.png) | ![GitHub workbench](docs/screenshots/github-workbench.png) |

## Built with

- [Electron](https://www.electronjs.org/) and [electron-vite](https://electron-vite.org/)
- React 19 and TypeScript
- [Tailwind CSS](https://tailwindcss.com/) and [shadcn/ui](https://ui.shadcn.com/) (Radix UI)
- [TanStack Table](https://tanstack.com/table) for the data grid
- [CodeMirror](https://codemirror.net/) for the JSON preview
- sql.js, pg, mssql and ioredis for the database connections
- [electron-builder](https://www.electron.build/) and electron-updater for builds and updates
- GitHub Actions for releases
- [Bun](https://bun.sh/) (npm works too)

## Download

You can get the installers from the [Releases page](https://github.com/hunternick87/arc-db-browser/releases).

## Project Setup

You need [Bun](https://bun.sh/) or [Node.js](https://nodejs.org/) with npm. If you want backups before PostgreSQL migrations you also need `pg_dump`, and if you want to make pull requests from the app you need the [GitHub CLI](https://cli.github.com/).

### Install

```bash
bun install
# or
npm install
```

### Development

```bash
bun run dev
# or
npm run dev
```

### Build

```bash
# For windows
$ npm run build:win

# For macOS
$ npm run build:mac

# For Linux
$ npm run build:linux
```

## Testing

There aren't any automated tests yet. To check that things work:

1. Run `npm run typecheck` to check the types
2. Run `npm run build` to make sure it builds
3. Run `npm run dev` and try it out:
   - Add a SQLite connection to any `.db` file, open a table, and add, edit and delete a row
   - Run a query like `SELECT * FROM <table> LIMIT 10;`
   - If you have a PostgreSQL, SQL Server or Redis server, test the connection and look through it
   - Open Migration, pick two databases, and look at the plan before applying it

## Auto-updates (GitHub Releases)

This app uses `electron-updater` and publishes update artifacts to GitHub Releases.

### Configure publish target

Set these environment variables when running `electron-builder`:

- `GH_OWNER` (the GitHub account that owns the repo, e.g. `hunternick87`)
- `GH_REPO` (e.g. `arc-db-browser`)
- `GH_TOKEN` (a GitHub token with `repo` scope for private repos, or `public_repo` for public repos)

The config is in [electron-builder.yml](electron-builder.yml).

### GitHub Actions (recommended)

This repo includes a workflow that builds installers when you publish a GitHub Release:

- Workflow: [.github/workflows/release.yml](.github/workflows/release.yml)
- Trigger: GitHub Release **published**
- Output: artifacts + `latest*.yml` uploaded to that Release (used by `electron-updater`)

Notes:

- The workflow expects the release tag to match `package.json` version (e.g. tag `v1.1.0` with version `1.1.0`).
- Linux builds `AppImage` + `deb` (snap is intentionally skipped in CI to avoid snapcraft setup).
- macOS builds an unsigned `dmg` by default; for a smooth macOS install experience you’ll want code signing/notarization later.

### Release

```bash
# Build + publish a Windows installer and update metadata
GH_OWNER=hunternick87 GH_REPO=arc-db-browser GH_TOKEN=<your-github-token> npm run build:win
```

### Frontend

Open **Updates** from the sidebar footer to check/download/install updates.

## Notes

- Saved connections, passwords included, are stored as plain JSON in the app's data folder (`config/connections.json`), so don't save important logins on a shared computer.
- The `.env` file only has the updater settings, no passwords or tokens.

## Recommended IDE Setup

- [VSCode](https://code.visualstudio.com/) + [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) + [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
