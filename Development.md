# Development

## What you need

- Rust stable, with `rustfmt` and `clippy`.
- Node 26 and npm.
- Docker, for the test database.
- [just](https://just.systems) for the shortcuts below, and [cargo-nextest](https://nexte.st) for the server tests.
- `sqlx-cli` 0.9 if you change SQL.

```bash
git clone https://github.com/gladsonsam/Vantyr.git
cd Vantyr
npm ci
just          # Lists every recipe.
```

One `npm ci` at the root covers the dashboard, the agent settings screen and the shared components.

## Repository layout

| Path | Contents |
| --- | --- |
| `server/` | Rust server and database migrations. |
| `protocol/` | Message types shared by server and agent. |
| `agent/` | Windows and Linux agent. Its settings screen is in `agent/ui-src/`. |
| `frontend/` | React dashboard. |
| `packages/` | Shared UI components and lint rules. |
| `crates/` | DNS server, web proxy, UniFi connection and other network code. |
| `deploy/home/` | Docker setup with DNS. |
| `tests/`, `tools/` | Frontend tests, and release, backup and test scripts. |

The agent is not part of the root Cargo workspace. Use `--manifest-path agent/Cargo.toml`.

## Run it

**Dashboard only, with made-up data:**

```bash
just demo
```

**Server and dashboard:**

```bash
just db-up        # Prints the DATABASE_URL to export.
export DATABASE_URL=postgres://vantyr:vantyr@127.0.0.1:55432/vantyr
SQLX_OFFLINE=true ENFORCE_HTTPS=false cargo run -p vantyr-server --bin vantyr-server
```

The server creates its tables and listens on port 9000. In a second terminal, start the dashboard:

```bash
just dev
```

Open the address Vite prints. It passes `/api` and `/ws` on to port 9000. The database lives in memory, so it is empty after its container stops.

**Dashboard against a server that is already running:**

```bash
echo 'VANTYR_API_TARGET=https://vantyr.example.com' > frontend/.env.live.local
just dev-live
```

This is the real server. What you change there is really changed.

## Checks and tests

| Command | Does |
| --- | --- |
| `just quick` | Formatting, lint and types. The same as CI on `main`. |
| `just server` | Formatting, Clippy and tests for the server and crates. Needs `DATABASE_URL`. |
| `just frontend` | Lint, types and builds, including the demo. |
| `npm run test:frontend` | Dashboard tests. |
| `just agent-ui`, `just agent` | The agent's settings screen, and the agent on your system. |
| `just check` | Server, SQL cache, dashboard and agent. Slow and heavy. |
| `just db-down` | Removes the test database. |

[server/docs/testing.md](https://github.com/gladsonsam/Vantyr/blob/main/server/docs/testing.md) explains the database tests and what is worth testing.

After some changes you must commit generated files too:

- SQL query: `just sqlx-prepare` updates `server/.sqlx`. See [database.md](https://github.com/gladsonsam/Vantyr/blob/main/server/docs/database.md).
- Server type used by the dashboard: `just types`.
- Schema: add a new file in `server/migrations`. Don't edit one that has been released.

## Agent

**Windows.** Install the Rust MSVC toolchain. `nasm` is optional and makes the video encoder faster.

```bash
npm run build -w agent/ui-src
cargo test --manifest-path agent/Cargo.toml --locked
npm run agent:dev      # Run it.
npm run agent:build    # Build the installer. Needs WiX.
```

**Linux.** Install the packages listed in the `justfile`, plus `clang`, `libclang-dev` and `nasm`, then run `just agent` from the repository root. Inside `agent/`, plain Cargo commands build for Windows, so pass `--target x86_64-unknown-linux-gnu` there. The [Linux agent guide](https://github.com/gladsonsam/Vantyr/blob/main/agent/packaging/linux/README.md) covers installing a build and what works on Linux.

**Check the Windows build from Linux:**

```bash
rustup target add x86_64-pc-windows-msvc
cargo install cargo-xwin
just agent-windows
```

The first run downloads the Windows SDK. This only checks that the code compiles. For a program you can run, use the `agent-test-build` workflow.

## GitHub workflows

| Workflow | Runs | Does |
| --- | --- | --- |
| `ci.yml` | On every push to `main`, or by hand | Formatting, lint and types only. No tests. |
| `full-validation.yml` | By hand, and inside every release | Clippy, all tests, SQL cache, generated types, dashboard builds, and the agent on Windows and Linux. |
| `agent-test-build.yml` | By hand | Builds an unsigned Windows agent, tries it on a real desktop, and keeps the program, pictures and logs for 3 days. |
| `react-doctor.yml` | By hand | Checks the React code. |
| `release.yml` | On a pushed `v*` tag | Runs full validation, builds everything and prepares a draft release. |
| `release-publish.yml` | When a release is published | Points the server image's `latest` tag at that release. |
| `release-resume.yml` | By hand | Finishes a release whose checks and agent builds passed but a later step failed. |

`ci.yml` does not run on pull requests or other branches. Run `full-validation.yml` on a branch before merging anything large.

## Make a release

1. On `main`, set the version and commit it:

   ```bash
   python3 tools/release_stamp.py v1.2.3 --stable
   git commit -am "Set release version to 1.2.3"
   git push
   ```

2. Tag that commit and push the tag:

   ```bash
   git tag v1.2.3
   git push origin v1.2.3
   ```

3. Wait for `release.yml`. It makes a draft release with the Windows installer, the Linux agent, update information and checksums.
4. Check that the draft has a `RELEASE_READY.json` file. It is added last, when every check and build has passed. **Never publish a draft without it.**
5. Edit the notes and publish.

Publishing moves the server image's `latest` tag to this version, and Windows agents start to see the update. Until then, only `ghcr.io/gladsonsam/vantyr/server:v1.2.3` has the new server.

Only plain versions such as `v1.2.3` are accepted. Signing the installer needs the `TAURI_SIGNING_PRIVATE_KEY` secret in the repository. If a step fails after the checks and agent builds passed, run `release-resume.yml` from `main` with the tag and the number of the failed run.

## Server connections

| Path | Used by | Signs in with |
| --- | --- | --- |
| `/api/...` | Dashboard | Session cookie. Changes also need the `X-CSRF-Token` header. |
| `/ws/view` | Dashboard, for live updates and remote control | Session cookie |
| `/ws/terminal` | Dashboard terminal | Session cookie |
| `/ws/agent` | Agents | The device's own token |
| `/api/agent/enrollment/claims` | New agents | Pairing code, or an admin's approval |
| `/api/integration/agents/live` | [Home Assistant](Home-Assistant) and similar | `INTEGRATION_API_TOKEN` |
| `/healthz`, `/readyz` | Health checks | Nothing |
| `/metrics` | Prometheus | Nothing |

The DNS server and web proxy have their own connections and tokens. The dashboard's API is not a public API and can change in any version.

## More detail

- [Server architecture](https://github.com/gladsonsam/Vantyr/blob/main/server/docs/ARCHITECTURE.md) and the rest of [server/docs](https://github.com/gladsonsam/Vantyr/tree/main/server/docs)
- [Agent architecture](https://github.com/gladsonsam/Vantyr/blob/main/agent/docs/ARCHITECTURE.md), [server commands](https://github.com/gladsonsam/Vantyr/blob/main/agent/docs/server-commands.md) and the rest of [agent/docs](https://github.com/gladsonsam/Vantyr/tree/main/agent/docs)
- [Dashboard source guide](https://github.com/gladsonsam/Vantyr/blob/main/frontend/src/README.md)
- [Protocol guide](https://github.com/gladsonsam/Vantyr/blob/main/protocol/README.md)
