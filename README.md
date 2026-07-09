# SSMS Environment Colorizer

A SQL Server Management Studio **22** extension that makes it visually impossible to forget which environment you are connected to — and stops you before destructive SQL runs on production.

- A prominent colored **banner strip** at the top of every connected query window: environment name, server, database and login. PROD is unmistakably red.
- Environment detection driven primarily by your **SSMS Registered Servers** (group paths like `Local Server Groups/PROD/...`), with display-name tokens and hostname patterns as fallbacks, and explicit per-server overrides that always win.
- A blocking **production safety warning** before `RESTORE`, `TRUNCATE TABLE`, or `DELETE` without a `WHERE` clause executes on a PROD connection (more statement types optional). SQL is analyzed with Microsoft's T-SQL parser (ScriptDom) — keywords inside comments or strings never trigger it.
- Optional **Central Management Servers** support: classify servers by the shared registration groups hosted on your CMS (opt-in, read-only, Windows auth).
- Local by default: no telemetry, passwords never read, no SQL executed, and no network calls at all unless you explicitly enable CMS enumeration (which then runs only read-only registration lookups).

| Environment | Default color | Banner |
|---|---|---|
| PROD | `#D32F2F` red | `⚠ PRODUCTION  |  SQLPROD01  |  FinanceDB  |  sa` |
| STAGE | `#F9A825` amber | `STAGE  |  sql-stage-01  |  DW` |
| QA | `#1976D2` blue | `QA  |  qa-sql01  |  ReportDB` |
| DEV | `#388E3C` green | `DEV  |  SQLDEV01  |  Sandbox` |
| UNKNOWN | `#616161` gray | `UNKNOWN  |  someserver` |

---

## Requirements

- SQL Server Management Studio **22** (the extension targets `Microsoft.VisualStudio.Ssms [22.0,23.0)`).
- Windows x64 or ARM64 (the assemblies are AnyCPU, as required for SSMS on ARM64).

> Note: Microsoft does not officially support third-party extensions in SSMS 21/22. This extension uses the same mechanisms as established SSMS extensions (SSMS Toolbox, SSMS EnvTabs, ssms-executor, …) and is defensive throughout, but a future SSMS update can break private APIs. Everything degrades gracefully — worst case you lose a feature, not SSMS. See `docs/DEVELOPER-NOTES.md` for exactly which private APIs are touched.

## Building

1. On Windows, install **Visual Studio 2022** with the **Visual Studio extension development** workload (plus ".NET desktop development").
2. Open `SSMSEnvironmentColorizer.sln`, set configuration to `Release`, build.
   Or from a *Developer Command Prompt*:

   ```
   msbuild src\SSMSEnvironmentColorizer.Extension\SSMSEnvironmentColorizer.Extension.csproj /restore /p:Configuration=Release
   ```

3. The installer appears at `src\SSMSEnvironmentColorizer.Extension\bin\Release\SSMSEnvironmentColorizer.Extension.vsix`.

Run the unit tests with `dotnet test` (on Windows this exercises both the ScriptDom engine used inside SSMS and the fallback scanner; on Linux/macOS/CI without .NET Framework use `dotnet test -p:SandboxBuild=true`). A ready-made GitHub Actions workflow is included at `.github/workflows/build.yml`.

## Installing into SSMS 22

SSMS 22 has **no Extensions → Manage Extensions dialog**; you install the VSIX directly:

1. Close all SSMS instances.
2. Install with SSMS's own VSIX installer (double-clicking the `.vsix` may pick Visual Studio's installer instead, which also works — it detects SSMS 22 as a target — but the explicit path is unambiguous):

   ```
   "C:\Program Files\Microsoft SQL Server Management Studio 22\Common7\IDE\VSIXInstaller.exe" SSMSEnvironmentColorizer.Extension.vsix
   ```

3. Confirm the "SSMS Environment Colorizer" prompt and let it finish.
4. Start SSMS. On first launch after an install SSMS may take a little longer (extension cache rebuild).
5. Verify: **Tools → SSMS Environment Colorizer** should be in the menu.

### Uninstalling

```
"C:\Program Files\Microsoft SQL Server Management Studio 22\Common7\IDE\VSIXInstaller.exe" /uninstall:SSMSEnvironmentColorizer.9c2f7c31-2a6b-4b7c-9d1e-5e0d8b6f4a21
```

(Or re-run the VSIX installer, which offers uninstall.) Settings and logs are plain files you can delete afterwards:
`%APPDATA%\SSMSEnvironmentColorizer\` and `%LOCALAPPDATA%\SSMSEnvironmentColorizer\`.

## Using Registered Servers for detection (recommended)

The most reliable signal is your Registered Servers **group structure**. In SSMS:

1. **View → Registered Servers** (Ctrl+Alt+G).
2. Right-click **Local Server Groups → New Server Group…** and create groups named `PROD`, `STAGE`, `QA`, `DEV` (or `Production`, `Staging`, `Test`, `UAT`, `Development`, `LIVE` — all recognized by default, and the keyword lists are configurable).
3. Right-click a group → **New Server Registration…** and register your servers inside the matching group. Sub-groups work too: `Local Server Groups/Production/Payroll/SQL01` is PROD.

The extension reads registrations through the SMO `RegisteredServersStore` API inside SSMS; if that is unavailable it parses `RegSrvr.xml` read-only (several SSMS 18–22 locations are probed automatically). Passwords are never read, decrypted, logged, or stored, and the store is never written to.

If nothing is found automatically: export your registrations (right-click **Local Server Groups → Tasks → Export…**, *without* passwords) and load the file via **Tools → SSMS Environment Colorizer → Import Registered Servers XML…**.

Changed your registrations? **Tools → SSMS Environment Colorizer → Refresh Registered Servers** — no restart needed.

### Central Management Servers (optional, off by default)

Registrations hosted on a **Central Management Server** live in `msdb` on the CMS instance, not in any local file — reading them requires a SQL connection, so this is strictly opt-in. Set `"enableCmsServers": true` (settings.json or Tools → Options), then Refresh Registered Servers. What happens when enabled:

- The extension finds your CMS instances from the local Registered Servers store (or an explicit `"cmsServers": ["CMS01"]` list) and runs two **read-only SELECTs** against the documented views `msdb.dbo.sysmanagement_shared_server_groups` / `sysmanagement_shared_registered_servers` — on refresh/startup only, always on a background thread, 5s connect timeout.
- Authentication is **Windows only** (CMS supports nothing else), so there are still no credentials to store.
- Connection security is yours to control: `"cmsEncrypt": true` (TLS on/off) and `"cmsTrustServerCertificate": false` (set `true` for self-signed certificates on trusted networks — corporate environments without a CA-issued SQL certificate typically need this).
- Group paths classify exactly like local ones (`Central Management Servers/CMS01/PROD/… → PROD`), with one deliberate rule: the **CMS host name segment is never keyword-matched**, so a CMS called `prod-cms-01` doesn't mark every server under it as PROD.
- Any CMS that can't be reached is logged and skipped — never an error popup.

### Detection priority

1. **Explicit override** in settings (`serverOverrides`, supports `*`/`?` wildcards) — always wins.
2. **Registered Server group path** (e.g. anything under a `PROD` group).
3. **Registered Server display name** tokens (e.g. "Payroll PROD").
4. **Hostname patterns** (e.g. `prod-sql-01`, `sqlprod01`) — can be disabled.
5. Otherwise **UNKNOWN** (gray).

Matching is case-insensitive and understands `SERVER`, `server.domain.com`, `SERVER,1433`, `SERVER\INSTANCE`, `tcp:` / `np:` prefixes and `(local)`. When several rules match at the same priority, the highest-risk environment wins: PROD > STAGE > QA > DEV > UNKNOWN.

## Production safety warning

With a PROD connection active, pressing **F5 / Ctrl+E / Execute** first analyzes the SQL that would run (the selection if you have one, otherwise the whole editor — exactly what SSMS would execute). If it contains a risky operation, a modal dialog shows the environment, server, database and the detected operations. **Cancel is the default button and Escape cancels**; execution continues only if you explicitly click Continue. Optionally require typing `PROD` first (`requireTypedConfirmationForProd`).

Detected by default: `RESTORE DATABASE`/`RESTORE LOG`, `TRUNCATE TABLE`, `DELETE` without `WHERE` (including `DELETE … JOIN` without `WHERE`). Optional (off by default): `UPDATE` without `WHERE`, `DROP TABLE`/`DROP DATABASE`, `ALTER DATABASE`, `MERGE`. By default only PROD warns; add `"STAGE"`, `"QA"`, `"DEV"` to `safetyWarningEnvironments` to extend it.

If the T-SQL parser cannot parse the text, the extension falls back to conservative detection: on PROD, the presence of RESTORE / TRUNCATE / DELETE (outside comments and strings) warns even if safety can't be proven. The extension never executes SQL itself and never blocks execution due to its own internal errors (fail-open, logged).

## Settings

Stored at `%APPDATA%\SSMSEnvironmentColorizer\settings.json` (see `samples/settings.sample.json` for the full schema with all defaults). Edit via:

- **Tools → Options → SSMS Environment Colorizer** — common toggles (enable, banner, heights, safety switches).
- **Tools → SSMS Environment Colorizer → Open Settings** — the JSON itself, for colors, keywords and overrides.
- **Import/Export Settings JSON…** menu items for sharing a team standard.

Changes made through the UI apply immediately; direct JSON edits apply after **Refresh Registered Servers** or restart. Corrupt settings files are backed up beside the original (`settings.json.corrupt-<timestamp>.bak`) and recreated with defaults. Invalid hex colors fall back to the default palette per entry.

"Also apply color to SSMS query status bar" (default **off**) tints the SSMS shell status bar with the environment color. It never touches the per-connection custom colors you may have configured in SSMS's own connection dialog.

## Logs & troubleshooting

Extension log: `%LOCALAPPDATA%\SSMSEnvironmentColorizer\logs\extension.log` — startup, settings load, registered-server count and source, every classification decision, warnings for degraded features. No credentials, no SQL text.

**Menu missing / extension not loading:**

1. Check SSMS's activity log: `%APPDATA%\Microsoft\SSMS\22.0_<instanceid>\ActivityLog.xml`. Search for `SSMSEnvironmentColorizer` or the package GUID `7a9c4c31-2a6b-4b7c-9d1e-5e0d8b6f4a21`.
2. No entry at all → the VSIX wasn't registered for SSMS: re-run the install using SSMS 22's own `VSIXInstaller.exe` (path above), then start SSMS once with `ssms.exe /setup` to rebuild caches.
3. For verbose logs, set the environment variable `VsLogActivity=1` before launching `ssms.exe` (or run `ssms.exe /log`).
4. Stale caches after upgrade: delete `%LOCALAPPDATA%\Microsoft\SSMS\22.0_<id>\ComponentModelCache` (and if desperate, the whole `22.0_<id>` folder — SSMS recreates it).
5. ARM64: make sure you built AnyCPU (this repo's projects are); x64-only builds silently fail to load on ARM64 CLR.

**Banner not appearing:** the banner only shows for *connected* SQL query windows; check Tools → SSMS Environment Colorizer → Show Current Connection Environment to see what the extension detected, then the log for `Classified …` lines. If the log warns that ScriptFactory is unavailable, connection detection is running in caption-parsing fallback mode — banners still work but may lag a second.

**No safety warning on PROD:** the log line `Execution guard hooked 'Query.Execute'` must be present. If the guard could not hook the command in your build, that limitation is logged loudly at startup and the banner still protects you visually.

## Known limitations

- SSMS extensibility is unsupported by Microsoft; a future SSMS 22.x servicing release could change internals. All such access is reflection-based with fallbacks, so failures degrade single features and are logged, never crash SSMS.
- Database name comes from SSMS's connection info or the window caption; immediately after `USE somedb` the caption update can lag ~1 s. The banner shows environment + server first and fills the database in when available (per spec).
- The execution guard hooks the shell command `Query.Execute` (which F5/Ctrl+E/toolbar route through). Exotic execution paths (e.g. SQLCMD-mode toolbar plugins from other extensions) may bypass it.
- CMS-hosted registrations require the opt-in `enableCmsServers` feature (they live in msdb on the CMS instance, so enumeration needs a SQL connection); with it off, only the CMS instances themselves — not the registrations they host — are classified.
- The conservative fallback scanner (used only when ScriptDom can't parse) is deliberately paranoid: it may warn about a DELETE that is actually safe. That trade-off is intentional for PROD.
- The optional status-bar tint colors the SSMS shell (bottom) status bar, not the per-query-window status bar, to avoid fighting SSMS's own per-connection colors.

## Repository layout

```
SSMSEnvironmentColorizer.sln
src/SSMSEnvironmentColorizer.Core/        detection, settings, RegSrvr parsing, T-SQL risk analysis (no VS/SSMS deps)
src/SSMSEnvironmentColorizer.Extension/   VSIX: package, Tools menu, banner margin, monitor, execution guard
tests/SSMSEnvironmentColorizer.Tests/     xunit suite (net8.0 everywhere, +net472/ScriptDom on Windows)
samples/settings.sample.json              full settings schema
samples/RegisteredServers.sample.regsrvr  example export for the import command
docs/DEVELOPER-NOTES.md                   SSMS 22 extension model, APIs used (incl. private ones), design notes
```
