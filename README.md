# eDIN+ Gateway Control

Electron desktop app for an eDIN+ / Mode lighting NPU. **HTTP is the main path** (`POST /gateway?` and `GET /info`). TCP port 26 is only used if HTTP fails, or if Setup is set to TCP only. Each NPU accepts **four** TCP sessions — this app keeps at most one and FIN-closes it.

**Current version:** 1.5.1 — [changelog](CHANGELOG.md)

## Features

- **Control** — rooms, scenes, live `?SCNS` / `!SCNSTATE` feedback (sensor / PIR rows do not clear the lighting scene)
- **Adjust** — channel sliders, Flash, nudge
- **DALI** — loop identify / BST
- **EM Dali** — eTEST-style emergency commissioning and IEC 62386-202 tests
- **Keypad** — `$BTNSTATE`
- **Setup** — IP, HTTP vs TCP, `/info` catalog, command log, optional verbose diagnostics

## Download

The Windows portable exe is the supported build. No installer.

- **Releases:** https://github.com/AxiumDND/eDinPlusGateway/releases
- After the Release workflow runs, the file is `eDIN-Plus-Gateway-Control-X.Y.Z.exe`

## Run from source

```bash
git clone https://github.com/AxiumDND/eDinPlusGateway.git
cd eDinPlusGateway
npm install
npm start
```

Preview the UI in a browser (demo rooms, no gateway):

```bash
npx --yes serve -l 8765
# open http://127.0.0.1:8765/index.html?preview=1
```

Requires Node.js 22.12 or newer (`electron` in `package.json` declares that). CI uses Node 22.

## Project structure

```
main.js                  Electron main process (package.json "main"): HTTP, then TCP port 26
preload.js               contextBridge IPC for the window
index.html               Shell: Control, Adjust, DALI, EM Dali, Keypad, Setup
renderer.js              Page behavior
style.css                Layout
gateway-http.js          POST /gateway? and when to skip HTTP
gateway-tcp.js           One TCP session, FIN-close (the NPU allows four)
gateway-protocol.js      Replies, scene events, /info CSV (also loaded in the page)
em-dali.js               IEC 62386-202 emergency commands (also loaded in the page)
assets/                  Logo and icons
build/                   electron-builder icon (build/icon.ico)
docs/gateway-interface.md
gateway_readme.md        Long command list
GatewayPDFs/             Mode Lighting Volumes 1–3
scripts/changelog-notes.js
test/                    node:test files (npm test)
.github/workflows/       test.yml on push to main and on pull requests; release.yml on v* tags
package.json             Version, scripts, Windows portable build (1.5.1)
CHANGELOG.md
LICENSE
```

Scripts in `package.json`: `start` (`electron .`), `test` (`node --test test/*.test.js`), `pack` (unpacked dir), `dist` and `build` (unsigned Windows portable x64, no installer), `changelog`. Packaged output goes to `dist/` and is not committed.

## Tests

```bash
npm test
```

GitHub Actions runs the same suite on every push to `main` and on pull requests.

## Docs

- [docs/gateway-interface.md](docs/gateway-interface.md) — Volumes 1–3 working map (HTTP first, EM Dali, `/info`, scene events)
- Official Mode PDFs in [`GatewayPDFs/`](GatewayPDFs/)
- Long command dump: [`gateway_readme.md`](gateway_readme.md)

## Release a new version

1. Bump **only** `package.json` / `package-lock.json` (the UI reads `app.getVersion()` in the exe).
2. Add a `## [X.Y.Z]` section at the top of `CHANGELOG.md`.
3. Merge to `main` and wait for Tests to pass.
4. Tag and push:

   ```bash
   git tag -a vX.Y.Z -m "eDIN+ Gateway Control X.Y.Z"
   git push origin vX.Y.Z
   ```

5. The **Release** workflow builds the portable Windows exe, zips, `SHA256SUMS.txt`, and publishes the GitHub Release.

Primary artifact name: `eDIN-Plus-Gateway-Control-X.Y.Z.exe`

## License

MIT — see [LICENSE](LICENSE).
