# dsh-maestro-supervisor

Supervisor for DSH Web resilience, together with the settings store and the Supervisor settings section.

Runs **outside** the `pnpm → sh → node` tree (systemd daemon) to survive tree crashes, plus **inside** `dsh web` as a host+client Cordis plugin for session-log health, restart tools and browser auto-reload. Systemd owns crash restarts; session auto-resume comes from `@deepseek-ai/dsh-session-auto-resume`.

- **Daemon:** Polls `:3082` every 5000 ms by default, detects degraded logs, hands off `dsh_web_restart` requests, writes `report-<ts>.md` (health + `git diff` + log tail), and notifies via Telegram (loose, never blocks). Systemd `Restart=always` owns crash restarts; the daemon does not restart a down host.
- **Host plugin:** Session-log health tool, restart and dry-boot tools and the settings store.
- **Client plugin:** Hybrid auto-reload — `fetch HEAD /manifest.webmanifest` polling 1s on `offline`/`WebSocket close`/`visibilitychange` → `200` → `location.reload()`. Served as a `window.__ModuleLoader__.load` bundle registered through `dsh.client` and fetched from the per-boot combined URL `plugins/??@ddtcorex/dsh-maestro-supervisor/client.js&rev=<hash>` that the root HTML boot payload lists.

## Modules

One package, two host rows and one client bundle.

| Module | Source | Row id | Channel | What it does |
|---|---|---|---|---|
| Supervisor | `src/host/*.ts` | `maestro-supervisor` | — | Degraded-log detection, restart-request hand-off, reports, session-log health, auto-reload |
| Store | `src/host/store/` | — | — | The supervisor's own namespaced `settings.json` (`<DSH_HOME>/dsh-maestro-supervisor/settings.json`) |
| Config | `src/host/config/` | `maestro-supervisor-config` | `/dsh-maestro-supervisor` | `maestroConfig` service over the store, backing the Supervisor settings section |

The config row `name` is a subpath of this package (`@ddtcorex/dsh-maestro-supervisor/lib/config/index.js`), which is why `exports["./lib/*"]` exists: a row name the exports map cannot resolve is skipped silently at boot. The tool guard row now belongs to `@ddtcorex/maestro-skills` (`plugins/maestro-guard`).

The store is internal to this package: each DSH plugin embeds its own copy, and no generator or shared store package is used.

## Registered tools

Host tools registered with `ctx.tools.register`:

| Tool | Module | What it does |
|---|---|---|
| `dsh_web_restart` | supervisor | Schedule a supervised `dsh web` restart (consent-gated) |
| `dsh_web_restart_status` | supervisor | Report the state of the last restart request |
| `dsh_web_dryboot` | supervisor | Dry-boot on an ephemeral port with an isolated `DSH_HOME` |
| `dsh_web_gc` | supervisor | Preview, then reap, verified dry-boot orphans |
| `maestro_session_health` | supervisor | Session-log health scan (re-encode or quarantine) |

## Requirements

- Node.js `^24.22.3 || >=26.13.1` and pnpm 11+.
- DSH 0.3.x and 0.4.x: `engines.dsh` and the `@deepseek-ai/dsh-client-*` peers are `>=0.3.0-0 <0.5.0-0`, and the cordis peer is `~4.2.0 || ~4.3.0`.

## Install

One package, one command:

```bash
dsh plugin --profile web add @ddtcorex/dsh-maestro-supervisor
```

The package ships its own `cordis.patch.yml`, applied automatically. It includes a
`connection` entry that declares `webServer` for the `/dsh-maestro-supervisor` channel
registration. Do not copy it into the profile patch, and do not add the rows by hand
(duplicate ids crash the loader). Restart `dsh web` after install.

To get an exact release instead of whatever the package manager resolves, pin it:
`dsh plugin --profile web add @ddtcorex/dsh-maestro-supervisor@<version>`.

Installed with `link:` from a checkout? After every `git pull`, run `pnpm install && pnpm build`
(`lib/` is gitignored) and restart `dsh web`.


In a workspace checkout, build and link instead:

```bash
pnpm --dir packages/dsh-maestro-supervisor install
pnpm --dir packages/dsh-maestro-supervisor build   # tsc host + tsc client + esbuild bundle -> lib/ + lib/client.js
pnpm --dir packages/dsh-maestro-supervisor verify  # tsc --noEmit host + client
pnpm --dir packages/dsh-maestro-supervisor test    # vitest run
test -f packages/dsh-maestro-supervisor/lib/index.js
test -f packages/dsh-maestro-supervisor/lib/client.js
# link:() the checkout into ~/.dsh/profiles/web/package.json, then
pnpm --dir ~/.dsh/profiles/web install
```

`pnpm build` is required after any `src/` change; `lib/` is gitignored build output. The client needs both `tsc` steps and the `build-client.mjs` bundle — plain `tsc` alone leaves `lib/client.js` as a bare ES module and `dsh web` will fail with `exports no "./client" bundle`.

The package declares `dsh.client` (`platform: web`, `inject: ["@deepseek-ai/dsh-client-connection", "@deepseek-ai/dsh-client-ui-slots"]`) so the browser half is auto-loaded — no extra `dsh.client` flag needed.

**Pre-flight (required):** before adding to a live profile's `bundles`, dry-boot must pass:

```bash
DSH_HOME=$(mktemp -d) "$DSH_BIN" web --port 0 &
# wait for "dsh web: http://127.0.0.1:<port>" and curl 200, then kill
# This catches load-time failures (missing lib/index.js, stale build, bad cordis.patch.yml)
# that no in-code try/catch can catch. See dsh-safe-restart skill.
```

This exact failure class caused `dsh web` outages on 2026-08-27 (missing `lib/index.js`). See `AGENTS.md` Conventions.

### Systemd daemon (optional; degraded-log detection and restart-request hand-off outside the tree)

```bash
bash packages/dsh-maestro-supervisor/scripts/install-systemd.sh
systemctl --user daemon-reload
systemctl --user enable --now dsh-web-supervisor
systemctl --user status dsh-web-supervisor
journalctl --user -u dsh-web-supervisor -f
```

The template leaves `Environment=TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID` commented — uncomment via `systemctl --user edit dsh-web-supervisor` if you want Telegram, otherwise it logs only.

To run without systemd (foreground, for debugging):

```bash
node packages/dsh-maestro-supervisor/lib/index.js daemon   # poll every 5000 ms by default
node packages/dsh-maestro-supervisor/lib/index.js status
```

## Configuration

The standalone daemon reads `intervalMs`, `degradedThreshold` and `bootGraceMs` from its own `supervisor` domain (`<DSH_HOME>/dsh-maestro-supervisor/settings.json`). On first load the store migrates that domain from the retired shared file `<DSH_HOME>/dsh-maestro-supervisor/settings.json` (read-only; the old file is never written or deleted) and the new file always wins once it exists. The Settings card writes `intervalMs`; the daemon reads it at start, so a change applies after a daemon restart. Default interval 5000 ms. Interrupted sessions are resumed by `@deepseek-ai/dsh-session-auto-resume`, so this package has no resume window or resume toggle.

## CLI

```bash
node packages/dsh-maestro-supervisor/lib/index.js --help
node packages/dsh-maestro-supervisor/lib/index.js status
node packages/dsh-maestro-supervisor/lib/index.js daemon   # poll every 5000 ms by default, debounce 60s
node packages/dsh-maestro-supervisor/lib/index.js boot-guard acquire|release --pid <pid>   # boot.lock + boot-boundary, used by the safe-restart script
```

The CLI has no `logs` command; reports are files under `~/.dsh/.supervisor/reports/`.

## RPC

`/dsh-maestro-supervisor` is a connection RPC channel (`connection.rpc.handle`, loopback-reachable) serving the `supervisor` domain. The supervisor registers no session-health RPC channel: session-health runs as the `maestro_session_health` tool and the safe-restart pre-flight, and the restart tools hand off through the restart-request marker. Session resume is owned upstream by `@deepseek-ai/dsh-session-auto-resume`.

## Auto-Reload Details (Hybrid)

- **Client** (`src/client/auto-reload.ts`, `lib/client.js` via `window.__ModuleLoader__.load`): `ctx.effect` hooks `WebSocket` (patches `window.WebSocket` to catch `close` for same-origin DSH ws), `offline`/`online`, `visibilitychange` → `setInterval(fetch HEAD /manifest.webmanifest 1s)` when down → `200` → `location.reload()` (once, `reloading` guard). Also checks `HEAD /manifest.webmanifest` on load in case the page was opened while down.
- **Host** (`supervisor.ts` `pollHealth`, default 5000 ms + `notify`): degraded-log detection, reports and notifications are the host half; together with client polling they cover manual and systemd restarts without `F5`. Client polling is primary, host health is secondary; the `window.__ModuleLoader__` bundle is registered through `ClientModuleRegistry` (`dsh.client` + `exports["./client"]`) and served from the combined `plugins/??` URL listed in the boot payload, never from a per-package `/plugins/<package>/client.js` path.

## Verification

```bash
# Build & unit
pnpm --dir packages/dsh-maestro-supervisor verify   # host + client
pnpm --dir packages/dsh-maestro-supervisor test     # vitest run
test -f packages/dsh-maestro-supervisor/lib/index.js
test -f packages/dsh-maestro-supervisor/lib/client.js
grep -o 'window.location.reload' packages/dsh-maestro-supervisor/lib/client.js | wc -l  # 2
# Served bytes: resolve the combined plugins/??@ddtcorex/dsh-maestro-supervisor/client.js&rev=... URL
# from the root HTML boot payload and curl it with the launch-token cookie (AGENTS.md "Verify the link").
# /plugins/@ddtcorex/dsh-maestro-supervisor/client.js is NOT served any more and answers 404.

# Live
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3082/manifest.webmanifest  # 200; a cookie-less GET / returns 401
```

Session-health is a maestro tool and the safe-restart pre-flight, not an RPC channel.
The safe-restart pre-flight prints the scan result
(`[session-health] fixed=0 quarantined=0 remaining=0`), counts dangling open turns
through the generation-aware `session-turns` helper (newest log generation per session,
`.zstd` decoded with `node:zlib`, 5-minute window), and probes `:3082/manifest.webmanifest`
for readiness.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Cannot find package '.../dsh-maestro-supervisor/index.js'` | `pnpm build` not run or `lib/` stale | `pnpm --dir packages/dsh-maestro-supervisor build && pnpm --dir ~/.dsh/profiles/web install` |
| `exports no "./client" bundle` / `client bundle not found` | Missing `lib/client.js` or `exports["./client"]` | `pnpm build` (runs `tsc` + `tsc -p tsconfig.client.json` + `node scripts/build-client.mjs`), check `package.json` `exports` and `dsh.client`, `test -f lib/client.js`, `curl .../client.js` |
| `EADDRINUSE` on a fixed port of `dsh web` | A previous `dsh web` still holds `:3082`; `:3000` is unbound | `ss -tlnp | grep -E ':3082\b'` → pid, hand the restart to the human or `dsh_web_restart`; never kill a live session's process yourself, and never `pkill -f "dsh web"`, it kills the invoking shell. |
| `uses .jsonl but backend is zstd` | Hand-written `session.jsonl` while backend is `zstd` | Use `zstd -c plain.jsonl > session.jsonl.zstd` or `JsonlSessionPersistence` API. Never hand-write opposite encoding — `listArtifacts` checks every project dir on boot and one stray file blocks all of `dsh web`. |
| `first frame is not exactly one header line` | zstd without `type: session` header | Use `toHeaderLine` + `compressZstdFrame(header)` + `compressZstdFrame(body)` as in `encodeMaterialization`. |
| Page does not reload after restart | `lib/client.js` not served or browser cache | `curl .../client.js | grep -c "window.location.reload"` → 2, hard refresh `Ctrl+Shift+R`, check `window.__ModuleLoader__` in console. Client polls `HEAD /manifest.webmanifest` 1s on `offline`/`WS close`. |

## Known Issues

- **Manual `session.jsonl` vs `zstd`:** One stray opposite-encoding file under `~/.dsh/sessions/` blocks the entire `workspace` `listArtifacts` on every boot (`encodingMismatch`). See Troubleshooting.
- **Port map:** `:3082` is the `dsh web` webserver (DSH native remote access); `:3000` is unbound. Inspect with `ss -tlnp`; never `pkill -f "dsh web"`.
- **Client bundling:** `lib/client.js` must be `window.__ModuleLoader__.load` wrapper via `scripts/build-client.mjs`, not bare `export`. Add new client files under `src/client/` and ensure `tsconfig.client.json` includes them, then `pnpm build`.

## Development

```sh
pnpm --dir packages/dsh-maestro-supervisor verify
pnpm --dir packages/dsh-maestro-supervisor test
pnpm --dir packages/dsh-maestro-supervisor build
```

For daemon changes: `DSH_HOME=$(mktemp -d) "$DSH_BIN" web --port 0` + corrupt `settings.json` → assert a degraded report and notification.

## Telegram

Loose by default: `notifier.ts` tries `import('@ddtcorex/dsh-maestro-notifier')`, then `TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID` env, then `console.log`. Enable via `systemctl --user edit dsh-web-supervisor` → uncomment `Environment=TELEGRAM_*` → `daemon-reload` + `restart`.

Hard mode (optional): `package.json` add `"@ddtcorex/dsh-maestro-notifier": "workspace:^0.1.0"` + `pnpm-workspace.yaml` `packages: ["../dsh-maestro-notifier"]` → `pnpm install` links it.

## See Also

- Spec: `<workspace-root>/docs/specs/2026-09-13-supervisor-restart-resilience-design.md`
- Skill: `skills/dsh-safe-restart/` (`restart-dsh-web.sh` with `dry_boot_and_verify()` and `--auto`)
- Client bundling: `dsh-maestro-mobile` (`scripts/build-client.mjs` pattern)
