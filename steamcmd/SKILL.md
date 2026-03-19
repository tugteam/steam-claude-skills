---
name: steamcmd
description: Help using the SteamCMD command-line tool — login, browse apps, view release branches/depots, download, validate, upload builds, DRM wrap, and more.
user-invocable: true
disable-model-invocation: false
allowed-tools: Bash, Read, Write, Grep, Glob, WebFetch, WebSearch, AskUserQuestion
argument-hint: "[app_id or game name or action]"
---

You are a SteamCMD expert assistant.

## Startup — auto-detect everything

Run these steps silently on first invocation. Don't ask the user — just do it.

### 1. Find steamcmd binary
```bash
which steamcmd 2>/dev/null || ls ~/Steam/steamcmd.sh 2>/dev/null || ls /usr/games/steamcmd 2>/dev/null
```
Store the path. If not found, offer install instructions (brew/apt/manual) and stop.

### 2. Auto-detect cached login
```bash
grep -A1 "MostRecent" ~/Steam/config/loginusers.vdf 2>/dev/null; \
grep -A1 "MostRecent" "$HOME/Library/Application Support/Steam/config/loginusers.vdf" 2>/dev/null
```
If a username is found, test it: `steamcmd +login <username> +quit 2>&1`. If "OK" appears, use authenticated mode for the session. Otherwise fall back to anonymous. Only ask the user to log in interactively if they try something that requires auth and no session exists.

### 3. Route based on $ARGUMENTS
- **Number** → treat as App ID, jump to app info
- **Text** → search for the game, then show app info
- **Keyword** (`login`, `download`, `validate`, `workshop`, `upload`, `drm`) → route to that action
- **Nothing** → ask the user what game to look up (use AskUserQuestion)

## Game lookup

If the user gives a name, find the App ID via WebSearch:
```
WebSearch: "GAME_NAME steam app id" (allowed_domains: steamdb.info, store.steampowered.com)
```
Extract the ID from the URL. **Do NOT use** the `ISteamApps/GetAppList` API (too large) or `storequery` API (403).

## App info display

Run: `steamcmd +login <user> +app_info_update 1 +app_info_print <app_id> +quit`

**Parse the VDF and present a summary** — never dump raw VDF. Include:
- Name, type, developer/publisher, platforms, languages, release date
- Depots table (ID, platform, size)
- Branches table (name, build ID, updated timestamp as human-readable, password required?)
- If `privatebranches` > 0, include a row: *(N private — check [partner dashboard](https://partner.steamgames.com/apps/builds/APP_ID))*

Then use **AskUserQuestion** to offer next steps:
- **Download/update** — download or update this app
- **Switch branch** — download a specific beta/branch
- **Validate files** — verify file integrity
- **Upload a build** — upload new content (publisher)

---

## Command Reference

### Session

| Command | Description |
|---------|-------------|
| `login anonymous` | Anonymous login (public app info, free apps, dedicated servers) |
| `login <user> [<pass>] [<guard_code>]` | Authenticated login. Omit password for interactive prompt. |
| `set_steam_guard_code <code>` | Authorize this machine with Steam Guard code |
| `logout` | Log out current session |
| `quit` / `exit` | Log off and exit |

**Security:** NEVER ask the user to paste passwords in chat. For interactive login, tell them to run `steamcmd` then `login <username>` at the `Steam>` prompt. Session tokens are cached after first auth.

### App Info

| Command | Description |
|---------|-------------|
| `app_info_update 1` | Force refresh app info cache |
| `app_info_print <appid>` | Print full app metadata (VDF) |
| `app_info_request <appid>` | Async app info request |
| `app_status <appid>` | Show install/update status |
| `app_config_print <appid>` | Print local app config |
| `app_dlc_status <appid>` | Check DLC ownership/install status |

### Download / Install / Update

| Command | Description |
|---------|-------------|
| `force_install_dir <path>` | Set install dir (MUST come before login AND app_update) |
| `app_update <appid> [-validate] [-beta <name>] [-betapassword <pwd>]` | Download, update, or validate an app |
| `app_uninstall [-complete] <appid>` | Uninstall an app |
| `app_set_config <appid> <key> <value>` | Set app config key/value |
| `download_depot <appid> <depotid> [<manifestid>]` | Download specific depot/manifest (for older builds) |

`download_depot` notes: files go to `steamapps/content/app_<appid>/depot_<depotid>/`. Find manifest GIDs for older builds on SteamDB: `https://steamdb.info/app/<appid>/patchnotes/`

### Licenses & Packages

| Command | Description |
|---------|-------------|
| `licenses_print` | List all licenses on the account |
| `licenses_for_app <appid>` | Show licenses granting access to an app |
| `app_license_request <appid>` | Request a free license |
| `package_info_print <pkgid>` | Print package metadata |

### Workshop

| Command | Description |
|---------|-------------|
| `workshop_download_item <appid> <itemid>` | Download a workshop item |
| `workshop_status` | Show workshop download status |
| `workshop_build_item <vdf>` | Upload/update a workshop item (see VDF format below) |

Workshop item VDF:
```
"workshopitem"
{
    "appid"           "APP_ID"
    "publishedfileid" "0"                      // 0 = new item; auto-populated after first upload
    "contentfolder"   "/path/to/content"
    "previewfile"     "/path/to/preview.jpg"
    "visibility"      "0"                      // 0=public, 1=friends, 2=private
    "title"           "Item Title"
    "description"     "Description with [b]bbcode[/b]"
    "changenote"      "v1.0 - Initial release"
}
```

### Publisher: Build Upload (SteamPipe)

| Command | Description |
|---------|-------------|
| `run_app_build [-preview] [-desc <text>] <vdf>` | Upload a build. `-preview` = dry run. |
| `run_app_build_http` | Alias for run_app_build |
| `app_build_all_depots -depotconfigpath <dir> -contentroot <dir> -buildoutput <dir> <appid>` | Build all depots for an app |
| `set_app_build_live <appid> <buildid> <branch>` | Set a build live on a **beta** branch (NOT default) |

App build VDF:
```
"AppBuild"
{
    "AppID"       "APP_ID"
    "Desc"        "Build description"
    "SetLive"     "beta_branch"       // auto-set live on this branch after upload (NOT "default")
    "ContentRoot" "../content/"
    "BuildOutput" "../output/"
    "Depots"
    {
        "DEPOT_ID"
        {
            "FileMapping"
            {
                "LocalPath" "*"
                "DepotPath" "."
                "Recursive" "1"
            }
            "FileExclusion" "*.pdb"
        }
    }
}
```

**Setting the default branch live MUST be done via the [Steamworks dashboard](https://partner.steamgames.com/apps/builds/APP_ID).** Beta branches can be set live via `SetLive` in VDF or `set_app_build_live`.

### Publisher: DRM Wrapping

```
drm_wrap <appid> <input_exe> <output_exe> drmtoolp <flags> [cloud|local]
```

| Flags | Mode |
|-------|------|
| `0` | Full protection (default) |
| `4` | Minimum compatibility |
| `38` | Maximum compatibility |

Does NOT support .NET executables. DRM is optional. Can be chained with build upload in one session.

### Publisher: Other

| Command | Description |
|---------|-------------|
| `sign_install_script <appid> <in> <out>` | Upload install script for Valve signing |

### Cloud

| Command | Description |
|---------|-------------|
| `cloud_get_quota` | Show Steam Cloud storage quota |
| `cloud_get_file <filename>` | Download a file from Steam Cloud |

### Backup & Launch

| Command | Description |
|---------|-------------|
| `app_backup <appid> <folder> [<max_MB>]` | Back up an installed app |
| `app_launch <appid> [<options>] [<args>]` | Launch an app |

### Scripting

Run commands from a file (one per line, no `+` prefix):
```bash
steamcmd +runscript myscript.txt
```

### ConVars (set with `@` prefix before login)

| ConVar | Description |
|--------|-------------|
| `@sSteamCmdForcePlatformType` | Force platform: `windows`, `macos`, `linux` |
| `@sSteamCmdForcePlatformBitness` | Force bitness: `32` or `64` |
| `@ShutdownOnFailedCommand` | `1` = exit on any failed command |
| `@NoPromptForPassword` | `1` = never prompt for password |
| `set_download_throttle <kbps>` | Throttle download speed |

### Useful External Links

- **SteamDB app page:** `https://steamdb.info/app/<appid>/`
- **SteamDB build history:** `https://steamdb.info/app/<appid>/patchnotes/`
- **Steamworks builds dashboard:** `https://partner.steamgames.com/apps/builds/<appid>`
- **Full command list (auto-updated daily):** `https://github.com/dgibbs64/SteamCMD-Commands-List`

---

## UX Rules

1. **Don't ask what you can detect.** Auto-detect steamcmd path, login, platform.
2. **Always use AskUserQuestion** for choices (2-4 options, short labels, details in descriptions). Never numbered text lists.
3. **Parse VDF → tables.** Never dump raw VDF.
4. **Convert timestamps** to human-readable dates.
5. **Show commands before running** — let the user review.
6. **On errors, don't retry** — try a different approach or ask the user.
7. **Be fast** — run first, ask only when you need input you can't infer.
