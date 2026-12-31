# AniList–MAL Sync

[![Docker](https://img.shields.io/badge/docker-ghcr.io-blue)](https://github.com/Tareku99/anilist-mal-sync/pkgs/container/anilist-mal-sync)

A service to synchronize anime lists between AniList and MyAnimeList with support for bidirectional sync.

## Credits

Inspired by the original idea from [bigspawn/anilist-mal-sync](https://github.com/bigspawn/anilist-mal-sync).<br>
This is a clean-room rewrite in Python with a fresh codebase and architecture.

## Features

- **Bidirectional sync** with field-level conflict handling and review for ambiguous changes
- **One-way sync modes**: AniList → MAL or MAL → AniList
- **OAuth authentication** for both services
- **Docker deployment** with auto-configuration
- **YAML-based configuration** with validation
- **Rate limiting** and automatic retry logic
- **Web UI** for monitoring and configuration

### Planned Features

- Manga sync support
- Custom sync schedules per list type
- Webhooks for sync notifications

## Quick Start (Deployment)

### 1. Get API Credentials

**AniList:**
1. Visit https://anilist.co/settings/developer
2. Click "Create Client"
3. Set **Redirect URL** to (comma-separated, **no spaces**):
   ```
   http://localhost:18080/callback,http://YOUR-SERVER-IP:18080/callback
   ```
4. Copy the **Client ID** and **Client Secret**

**MyAnimeList:**
1. Visit https://myanimelist.net/apiconfig
2. Click "Create ID"
3. Set **App Redirect URL** to (one per line):
   ```
   http://localhost:18080/callback
   http://YOUR-SERVER-IP:18080/callback
   ```
4. Copy the **Client ID** and **Client Secret**

### 2. Deploy

**Option A: Docker Compose**

Download [docker-compose.yml](docker-compose.yml) and run these commands from the directory containing it. Keep the `data` directory for configuration and OAuth tokens when updating.

```bash
docker compose pull
docker compose up -d
```

**Option B: Unraid**

- **Via Community Applications**: Search for "AniList MAL Sync" in the Community Apps store
- **Manual Install**: Copy `anilist-mal-sync.xml` from this repo to `/boot/config/plugins/dockerMan/templates-user/` on your Unraid server

### 3. Configure

The container creates `data/config.yaml` on first run. Edit that file on the host and fill in your credentials before opening the web UI. The service waits for valid credentials before starting the dashboard.

```bash
nano data/config.yaml  # Or your preferred editor
```

```yaml
oauth:
  port: 18080                                                # REQUIRED
  redirect_uri: "http://YOUR-SERVER-IP:18080/callback"       # REQUIRED - Use your server's IP

anilist:
  client_id: "your_anilist_client_id"                        # REQUIRED
  client_secret: "your_anilist_client_secret"                # REQUIRED
  # username: "your_anilist_username"                        # OPTIONAL account check
  # auth_url: "https://anilist.co/api/v2/oauth/authorize"    # OPTIONAL - has defaults
  # token_url: "https://anilist.co/api/v2/oauth/token"       # OPTIONAL - has defaults

myanimelist:
  client_id: "your_mal_client_id"                            # REQUIRED
  client_secret: "your_mal_client_secret"                    # REQUIRED
  # username: "your_mal_username"                            # OPTIONAL account check
  # auth_url: "https://myanimelist.net/v1/oauth2/authorize"  # OPTIONAL - has defaults
  # token_url: "https://myanimelist.net/v1/oauth2/token"     # OPTIONAL - has defaults

sync:
  mode: "bidirectional"                                      # OPTIONAL
  interval: 360                                              # OPTIONAL - Minutes between syncs
  log_level: "INFO"                                          # OPTIONAL
  dry_run: false                                             # OPTIONAL

# token_file_path: "/app/data/tokens.json"                   # OPTIONAL - has default
```

Run `docker compose restart` so the container reads the new credentials. On Unraid, restart it from the Docker tab.

### 4. Authenticate

Check container logs for OAuth URLs, open them in your browser to authorize, and the service will start syncing automatically.

Docker reports whether the dashboard is reachable. **Sync Readiness** on the dashboard reports whether the latest sync attempt could use your configuration and authorized accounts. A fresh container can serve the dashboard while it waits for configuration or OAuth.

### 5. Access Web UI

Once running, access the web dashboard at:

```
http://YOUR-SERVER-IP:23080
```

The web UI provides:
- **Real-time status**: View current sync status, last sync time, next scheduled sync
- **Configuration editor**: Edit config.yaml directly from the browser with validation
- **Manual sync trigger**: Force an immediate sync without waiting for the schedule
- **Live monitoring**: See total sync count and last result

---

## Local Development

### Python

The native development setup runs the same `anilist-mal-sync` CLI as the container.

```bash
python -m venv .venv
source .venv/bin/activate  # PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
python -m pytest
```

To exercise the live sync, copy `config.example.yaml` to `data/config.yaml`, fill in your settings, use `http://localhost:18080/callback` for local OAuth, and run `anilist-mal-sync auth` followed by `anilist-mal-sync run`.

### Local image build

```bash
docker build -t anilist-mal-sync:local .
```

Set the Compose service image to `anilist-mal-sync:local` and run `docker compose up`.

## Image releases

Pull requests run tests and build without publishing. Markdown and documentation alone skip the application checks. On `main`, changes to `Dockerfile`, `.dockerignore`, `pyproject.toml`, `src/` or `config.example.yaml` (excluding Markdown) trigger publishing. The workflow publishes `:latest`, `:main`, and a `:sha-<commit>` tag to GHCR.

To publish a beta, open **Actions → Docker Release → Run workflow** and select a branch other than `main`. The selected branch needs the updated workflow. The image is published as `:beta` and `:beta-<commit>`.

For a versioned release, increase `[project].version` in `pyproject.toml` as part of the release PR. Once the change reaches `main` and the tested image publishes successfully, the same workflow creates the Git tag (for example, `v0.2.0`) and points the matching Docker tag to that image's digest. If tagging fails after image publishing, rerun the failed job. Existing version tags cannot be moved by this job.

## Available Commands

### `auth` - Interactive authentication setup for AniList and MyAnimeList

**Options:**
- `--service` (default: both) Options: anilist, mal, both - Which service to authenticate with

```bash
# Authenticate both services
anilist-mal-sync auth

# Authenticate individual services
anilist-mal-sync auth --service anilist  # AniList only
anilist-mal-sync auth --service mal      # MyAnimeList only
```

Opens browser for OAuth authorization. Tokens are saved to `data/tokens.json`.

**Token Expiration:**
- **MyAnimeList**: Tokens expire after 31 days, auto-refresh using refresh token
- **AniList**: Tokens expire after 1 year, requires manual re-auth

### `run` - Run sync service (default: continuous sync with web UI)

Default: Runs continuous sync at specified interval with web UI.
Use --once for single sync, --no-web-ui for headless mode.

**Options:**
- `--mode` (default: bidirectional) Options: anilist-to-mal, mal-to-anilist, bidirectional - Sync mode: one-way or bidirectional
- `--dry-run` - Simulate sync without making changes
- `--interval` (optional) - Override `sync.interval` from config in minutes; if omitted, uses the config value (default: 360 = 6 hours)
- `--log-level` (default: INFO) Options: DEBUG, INFO, WARNING, ERROR - Logging level
- `--once` - Run sync once and exit (no web UI, no continuous loop)
- `--no-web-ui` - Disable web UI (continuous sync only)
- `--port` (default: 23080) - Web UI port (default: 23080)
- `--host` (default: 0.0.0.0) - Web UI host

```bash
# Run with default settings (continuous sync with web UI)
anilist-mal-sync run

# Run sync once and exit
anilist-mal-sync run --once

# Preview a single sync without changing either anime list
anilist-mal-sync run --once --dry-run

# Run continuous sync without web UI
anilist-mal-sync run --no-web-ui

# Custom interval (in minutes)
anilist-mal-sync run --interval 60    # Every hour
anilist-mal-sync run --interval 1440  # Daily
```

Press `Ctrl+C` to stop.

**Sync configuration** is set in `config.yaml`:
```yaml
sync:
  mode: "bidirectional"  # Options: anilist-to-mal, mal-to-anilist, bidirectional
  interval: 360          # Sync interval in minutes (must be at least 1)
  dry_run: false         # Set to true to preview changes without applying
```

### Dry-run diff output

`run --once --dry-run` fetches both lists, plans the same additions and updates as a normal sync, and prints a JSON summary with `additions`, `updates`, `skipped_conflicts`, and `skipped`. Each change includes its direction, IDs, affected fields, and before/after values. The plan is sorted by MAL ID so repeated runs over unchanged lists produce stable output. Dry-run never calls list-update endpoints; OAuth may still refresh or request tokens so the lists can be read.

For a one-time check of a specific title, use `run --once --dry-run --mal-id 123`. Repeat `--mal-id` to include more titles. After inspecting the preview, omit `--dry-run` to apply changes only to those same IDs, provided dry-run is also disabled in the config.

Bidirectional sync records agreed values for each pair of accounts in the token directory. A field changed on one side since the last agreement can sync independently of other fields. Conflicting changes and first-run disagreements are reported for review. If an entry previously seen on both lists disappears from one list, sync reports it and skips re-adding it. Dry runs leave this history untouched.

Both lists are read from the accounts that own the access tokens. If you configure usernames, they must match those accounts. AniList `REPEATING` maps to MAL `completed` with the active rewatch flag set. Progress and the completed rewatch count sync separately from that flag. Ambiguous transitions are skipped, including a MAL rewatch ending without an increased count when AniList would otherwise increment it.

When adding a MAL entry to AniList, sync looks up its MAL ID directly. A single verified match can be added automatically. Duplicate IDs and same-title suggestions without a verified match are reported for review.

If either service returns an incomplete list page or chunk, the run stops before planning or writing any changes. Individual titles without a safe match are skipped, and the rest of a run can continue.

The MAL list reader includes all ratings so titles hidden by MAL's default API filter are still recognized as entries you already have.

Private AniList entries are excluded from sync in both directions. If AniList omits an entry's privacy setting, that entry is skipped as well. The app never copies private notes into a preview or new sync history.

With `sync.score_sync_mode: auto`, fractional AniList scores are compared at MAL's whole-number precision. When the scores are equivalent at that precision, an update to another field preserves the finer AniList score. Set `sync.score_sync_mode: disabled` to keep ratings independent, including for newly added titles.

Start and finish dates sync by default. Bidirectional sync fills in a missing date from the other service and keeps year-only and year/month precision. Once both sides have agreed on a date, a clear on one side can sync too. Conflicting dates, unsupported date formats, and changes that would place a start after its finish are reported instead of written.

Sync runs use an OS-backed lock in the configured token directory, preventing separate local processes that share that directory from syncing at the same time. AniList and MAL do not provide conditional list writes here, so an external edit made after the lists are fetched can still race with a pending update.

## How It Works

The service follows a unified flow for all commands, with automatic configuration validation, token management, and error handling.

### High-Level Execution Flow

```mermaid
flowchart TD
    Start([User Runs Command]) --> Init[1. INITIALIZATION<br/>Setup logging]
    
    Init --> ConfigExists{2. CONFIG FILE EXISTS?}
    
    ConfigExists -->|No| CreateTemplate[Create template from config.example<br/>Show message: Please edit config]
    ConfigExists -->|Yes| LoadConfig[Load config from YAML]
    
    CreateTemplate --> ConfigValidate
    LoadConfig --> ConfigValidate
    
    ConfigValidate{3. CONFIG VALIDATION<br/>Validate credentials}
    
    ConfigValidate -->|Valid| CommandSplit{4. Which command?}
    ConfigValidate -->|Not Valid| WaitLoop[WAIT 60s retry loop<br/>Show error, wait 60s<br/>All commands wait<br/>Ctrl+C to exit]
    
    WaitLoop --> ConfigValidate
    
    CommandSplit -->|AUTH| AuthFlow[OAuth Flow: Auth both services, Save tokens, Exit]
    CommandSplit -->|RUN| RunModeCheck{5. RUN MODE?}
    
    RunModeCheck -->|--once| ExecuteSync[6. EXECUTE SYNC]
    RunModeCheck -->|default| WebUIStart[Start Web UI server]
    RunModeCheck -->|--no-web-ui| MainLoop[7. RUN MAIN LOOP]
    
    WebUIStart --> MainLoop
    
    ExecuteSync --> TokenSyncDetails[6. EXECUTE SYNC<br/>See Token Loading & Sync Execution below]
    MainLoop --> ConfigCheck{Check config valid?}
    
    ConfigCheck -->|Not Valid| Wait10[Wait 10s<br/>gives user time to update/fix config]
    ConfigCheck -->|Valid| ExecuteSyncLoop[6. EXECUTE SYNC<br/>See Token Loading & Sync Execution below]
    
    Wait10 --> ConfigCheck
    
    TokenSyncDetails --> SyncResult{Sync Result}
    ExecuteSyncLoop --> SyncResultLoop{Sync Result}
    
    SyncResult -->|SUCCESS| PrintResults[Print results]
    SyncResult -->|ERROR| ExitOnce[Exit with error]
    
    SyncResultLoop -->|SUCCESS| WaitInterval[Wait for interval]
    SyncResultLoop -->|ERROR| WaitInterval
    
    PrintResults --> ExitOnce[Exit 0 or 1]
    WaitInterval --> ConfigCheck
    
    style ExecuteSync fill:#0969da,stroke:#0550ae,stroke-width:2px,color:#fff
    style ExecuteSyncLoop fill:#0969da,stroke:#0550ae,stroke-width:2px,color:#fff
    style TokenSyncDetails fill:#0969da,stroke:#0550ae,stroke-width:2px,color:#fff
    
    style Start fill:#1f883d,stroke:#1a7f37,stroke-width:2px,color:#fff
    style Init fill:#9a6700,stroke:#7c4a00,stroke-width:2px,color:#fff
    style ConfigCheck fill:#9a6700,stroke:#7c4a00,stroke-width:2px,color:#fff
    style ConfigValidate fill:#9a6700,stroke:#7c4a00,stroke-width:2px,color:#fff
    style AuthFlow fill:#1f883d,stroke:#1a7f37,stroke-width:2px,color:#fff
    style MainLoop fill:#cf222e,stroke:#a40e26,stroke-width:2px,color:#fff
    style WebUIStart fill:#0969da,stroke:#0550ae,stroke-width:2px,color:#fff
    style RunModeCheck fill:#9a6700,stroke:#7c4a00,stroke-width:2px,color:#fff
    style WaitLoop fill:#bc4c00,stroke:#953800,stroke-width:2px,color:#fff
    style ExitOnce fill:#82071e,stroke:#660018,stroke-width:2px,color:#fff
```

### Token Loading & Sync Execution

All sync operations follow this internal flow:

```mermaid
flowchart TD
    TokenSyncFlow[START: Token Loading & Sync Execution] --> TokenLoad[5. TOKEN LOADING]
    
    TokenLoad --> TokensFound{Tokens found?}
    
    TokensFound -->|Yes| CheckExpired{Token expired?}
    TokensFound -->|No| AutoAuth[Authorize services with missing tokens]
    
    AutoAuth -->|Success| TokenReady
    AutoAuth -->|Fail| ExitAuth[EXIT or Continue Loop]
    
    CheckExpired -->|Not Expired| TokenReady
    CheckExpired -->|Expired| RefreshToken{Try refresh MAL only}
    
    RefreshToken -->|Success| TokenReady
    RefreshToken -->|Fail| AutoAuth
    
    TokenReady[Tokens Ready] --> ClientCreate[6. CLIENT CREATION<br/>AniListClient, MALClient, SyncEngine]
    
    ClientCreate --> SyncExecute[7. EXECUTE SYNC<br/>engine.sync mode]
    
    SyncExecute --> SyncResult{Sync Result}
    
    SyncResult -->|SUCCESS| ReturnSuccess[Return Success]
    SyncResult -->|HTTP ERROR 401/403| ReAuth[Re-authenticate reauthenticate_services]
    SyncResult -->|OTHER ERROR| ReturnError[Return Error]
    
    ReAuth -->|Success| RetrySync[Retry sync once with new tokens]
    ReAuth -->|Fail| ReturnError
    
    RetrySync -->|Success| ReturnSuccess
    RetrySync -->|Fail| ReturnError
    
    style TokenSyncFlow fill:#0969da,stroke:#0550ae,stroke-width:2px,color:#fff
    style TokenLoad fill:#0969da,stroke:#0550ae,stroke-width:2px,color:#fff
    style ClientCreate fill:#0969da,stroke:#0550ae,stroke-width:2px,color:#fff
    style SyncExecute fill:#0969da,stroke:#0550ae,stroke-width:2px,color:#fff
    style ReturnSuccess fill:#1f883d,stroke:#1a7f37,stroke-width:2px,color:#fff
    style ReturnError fill:#cf222e,stroke:#a40e26,stroke-width:2px,color:#fff
    style ExitAuth fill:#cf222e,stroke:#a40e26,stroke-width:2px,color:#fff
```

**Key Behaviors:**
- **Config Validation**: All commands wait for valid configuration (60s retry loop)
- **Token Management**: Automatic token refresh for MAL, manual re-auth for AniList
- **Error Recovery**: Auto re-authentication on 401/403 errors with single retry
- **Continuous Operation**: `run` command continuously validates config and adapts to changes

### Error Scenarios

**Scenario 1: No Config File**
- Config file doesn't exist → Creates template from `config.example.yaml`
- Shows message: "Please edit the config file with your credentials"
- All commands continue after template creation

**Scenario 2: Invalid Config (Initial Validation)**
- Config has placeholder values → Shows detailed error message
- **All commands** wait in retry loop (60s intervals) until config is valid
- User can press Ctrl+C to exit

**Scenario 3: Invalid Config (During RUN Loop)**
- Config becomes invalid while `run` command is running
- Service pauses sync, waits 10s, then retries validation
- Service stays running, waiting for config to be fixed

**Scenario 4: No Tokens**
- Token file doesn't exist or tokens missing
- Auto-triggers OAuth authentication flow
- Continues with sync if auth succeeds

**Scenario 5: Expired Tokens**
- MAL: Auto-refreshes using refresh token
- AniList: Requires manual re-auth (no refresh token available)

**Scenario 6: Authentication Error During Sync**
- HTTP 401/403 during sync → Auto re-authenticates
- Retries sync once with new tokens
- Exits on failure (--once mode) or continues loop (continuous modes)

**Scenario 7: Config Changes During RUN**
- Config file modified while service running
- Reloads and revalidates config automatically
- Resumes sync if valid, pauses if invalid

### Token Refresh Logic

#### MAL Token Refresh

```mermaid
flowchart TD
    A[Token expired?] -->|No| B[Use existing token]
    A -->|Yes| C{Has refresh token?}
    C -->|Yes| D[Refresh via API]
    C -->|No| B
    D --> E{Success?}
    E -->|Yes| F[Save new tokens]
    E -->|No| G[Return None, trigger re-auth]
```

#### AniList Token Refresh

```mermaid
flowchart TD
    A[Token expired?] --> B[AniList has NO refresh tokens: 1 year expiry, manual re-auth required]
    B --> C[Return existing token: will fail on API call, trigger re-auth]
```

## Project Structure

```
src/anilist_mal_sync/
├── config.py          # Pydantic-based YAML configuration
├── cli.py             # Click CLI commands
├── anilist_client.py  # AniList API client
├── mal_client.py      # MyAnimeList API client
├── sync_engine.py     # Sync logic and conflict resolution
└── oauth.py           # OAuth flow and token management
```

## Contributing

See the [shared contribution guidelines](https://github.com/Tareku99/.github/blob/main/CONTRIBUTING.md). If you change CLI commands, sync behavior, authentication, configuration validation, or error handling, update the corresponding diagram in [How It Works](#how-it-works).

## Additional Resources

- **[Support and reporting](https://github.com/Tareku99/.github/blob/main/SUPPORT.md)** - Get help and support
- **[Troubleshooting](docs/troubleshooting.md)** - OAuth, synchronization, and configuration
- **[Report a vulnerability](https://github.com/Tareku99/.github/blob/main/SECURITY.md)** - Shared private reporting instructions
- **[Deployment security](docs/deployment-security.md)** - AniList-specific guidance for credentials, volumes, and network access
- **[Code of conduct](https://github.com/Tareku99/.github/blob/main/CODE_OF_CONDUCT.md)** - Community guidelines
- **[LICENSE](LICENSE)** - MIT License

## Support the Project

If you find this project useful, consider supporting its development:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/tareku)

[Buy me a coffee on Ko-fi](https://ko-fi.com/tareku) ☕
