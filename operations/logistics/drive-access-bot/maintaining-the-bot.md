---
description: For the next Logistics Director. Hosting, deployment and making changes
---

# Maintaining the Bot

{% hint style="warning" %}
This bot has admin-level access to the whole team Drive. Be careful with anything you change, and test it before you merge to `main`.
{% endhint %}

## Where things live

| What | Where |
| --- | --- |
| Code | [mihirgarg01/PSR-DriveBot](https://github.com/mihirgarg01/PSR-DriveBot) on GitHub |
| Server | Mihir Garg's personal server. For access, contact him on Discord: `@8knight` |
| Discord app | Discord Developer Portal, app ID `1560136528011989052`, owned by `8knight` |
| Google service account | Google Cloud project `psr-drivebot` (project number `465983997905`), owned by `secretary@purduesolar.org`. The service account uses domain-wide delegation and acts as `secretary@purduesolar.org` |
| Action logs | `#drive-bot` channel in the PSR Discord |
| Bot config | [`config.json`](https://github.com/mihirgarg01/PSR-DriveBot/blob/main/config.json) in the repo. It holds no secrets |

The repo's [README](https://github.com/mihirgarg01/PSR-DriveBot#readme) has the full setup guide, from creating the service account to adding the bot to a server. Use it if you ever need to rebuild the bot from scratch.

## Handing the bot over

Right now the server and the Discord app both belong to Mihir personally. Before he leaves PSR, either:

* **move them to the team.** Transfer the Discord app to a Discord team owned by a current officer, and run the bot on a server the team controls (see [Moving to a new server](#moving-to-a-new-server)), or
* **agree on a handover date** with the incoming Logistics Director and write it here.

## Deploying

Deploys are automatic: **anything merged into `main` is built and deployed to the server** by the GitHub Actions workflow [`.github/workflows/deploy.yml`](https://github.com/mihirgarg01/PSR-DriveBot/blob/main/.github/workflows/deploy.yml). You don't need to log into the server to ship a change.

The workflow runs two jobs:

1. **build.** Builds the Docker image and pushes it to `ghcr.io/mihirgarg01/psr-drivebot`, tagged both `latest` and with the commit SHA. The build compiles the TypeScript, so a type error fails here and nothing gets deployed.
2. **deploy.** SSHes into the server, then runs `docker compose pull drivebot` and `docker compose up -d drivebot`.

When the container starts, it registers the slash commands and then starts the bot. You never need to run `deploy-commands` by hand in production.

To redeploy without a code change, open **Actions → Deploy → Run workflow** on GitHub.

### Checking that a deploy worked

1. On GitHub, open **Actions** and check that both jobs of the latest **Deploy** run are green.
2. In Discord, run `/info`. **Up since** should match the time of the deploy, and **Last poll** should be under a couple of minutes ago.
3. If something looks wrong, look at the bot's logs on the server (in the deploy folder): `docker compose logs -f drivebot`. A healthy start prints `Logged in as ...` and `[watcher] polling every N min`.

### Rolling back

* **Normal way:** revert the bad commit on `main` (`git revert <sha>` and push, or the **Revert** button on the merged PR). The workflow deploys the reverted code.
* **Fast way (needs server access):** every build is also tagged with its commit SHA. On the server, set the image in `docker-compose.yml` to `ghcr.io/mihirgarg01/psr-drivebot:<last good sha>` and run `docker compose up -d drivebot`. Set it back to `latest` once `main` is fixed, or the next deploy won't take effect.

## Credentials and permissions

### On the server

These live in the deploy folder on the server, next to `docker-compose.yml`. None of them are in the repo.

| File | What it holds |
| --- | --- |
| `.env` | `DISCORD_TOKEN` (the bot token) and `DISCORD_CLIENT_ID` (the app ID above). The template is [`.env.template`](https://github.com/mihirgarg01/PSR-DriveBot/blob/main/.env.template) |
| `secrets/service-account.json` | The Google service account's JSON key |
| `data/` | The bot's database. See [The database](#the-database) |

### In GitHub Actions secrets

The deploy job uses these to SSH into the server: `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, `DEPLOY_PORT` (optional, defaults to 22) and `DEPLOY_PATH` (the deploy folder). The image push uses GitHub's built-in `GITHUB_TOKEN`, so it needs no extra secret.

### Google

The service account uses **domain-wide delegation**. Every request runs as `secretary@purduesolar.org` (`impersonateUser` in `config.json`), so that account needs admin rights over Reports and Groups, and **Manager** access on both Shared Drives.

The delegation in the Google Admin console (**Security → Access and data control → API controls → Manage Domain Wide Delegation**) must grant these scopes:

```
https://www.googleapis.com/auth/admin.reports.audit.readonly
https://www.googleapis.com/auth/drive
https://www.googleapis.com/auth/admin.directory.group.member
```

They let the bot read Drive audit events, remove permissions, and add members to groups.

### Discord

The bot connects to Discord's gateway, so it only needs the bot token and app ID. Who can use `/audit`, `/add` and the alert buttons is set in `config.json`: anyone with **Manage Server** (or Administrator) in Discord, plus any role listed in `managerRoleIds`.

{% hint style="danger" %}
Never commit keys or tokens to the repo. `.env`, `secrets/` and `data/` are gitignored, so keep them that way. If one leaks, rotate it right away in Google Cloud or the Discord Developer Portal, update the file on the server, and restart the bot with `docker compose up -d drivebot`.
{% endhint %}

## The database

The bot keeps its data in `data/` on the server, as a small embedded database (NeDB). It's plain newline-delimited JSON, so you can read it with `cat`.

| File | Contents |
| --- | --- |
| `alerts.db` | Every alert and its status (open / revoked / general / temporary) |
| `actionLog.db` | Every button action: who clicked, what it did, the result |
| `seenEvents.db` | Audit log events already processed. Entries expire after 30 days |
| `state.db` | Where the poller last read up to |

{% hint style="warning" %}
**Keep `data/` across deploys and server moves.** If it's lost, the buttons on old alerts stop working and the last 6 hours of sharing events get posted again.
{% endhint %}

## Each year

* **Update `managerRoleIds`** in `config.json` when the leadership roles change, then merge to `main`.
* **Check the `allowedGroups` list** in `config.json`. `/audit` flags any group that isn't on it.

  These are the groups currently on the list, all in Google Workspace:

  | Group | Email | Used for |
  | --- | --- | --- |
  | General Member | `general@purduesolar.org` | Team members who finished safety training. The **Add to general@** button and `/add` → Yes |
  | Temporary Member | `temporary@purduesolar.org` | Time-limited access. The **Make temporary** button and `/add` → No |
  | Leadership | `leadership@purduesolar.org` | Leads and directors |
  | Ops Restricted | `opsrestricted@purduesolar.org` | Restricted operations access |
  | Alumni | `alumni@purduesolar.org` | Alumni |
  | VIP | `vip@purduesolar.org` | VIP |

  If a group is added or renamed in Google Workspace, update `allowedGroups` too. If `general@` or `temporary@` change, update `generalGroup` and `temporaryGroup` as well.

* **Run `/audit`** after the annual access reset and clean up any direct shares it finds.
* **Check that the service account and the Discord token** still work and are owned by a current officer's account, not someone who graduated. Run `npm run check-google` locally to test the Google side without changing anything.

## Changing the bot

### Running it locally

You need Node 22 or newer.

```bash
npm install
cp .env.template .env      # fill in a token and the service account key path
npm run check-google       # read-only check that Google access works
npm run deploy-commands    # register slash commands (only when commands change)
npm run dev                # run with auto-reload
npm run typecheck          # same type check the deploy build does
```

{% hint style="warning" %}
A local copy with the real key and `config.json` acts on the **real** Drive. To test safely, point `guildId` and `driveLogsChannelId` at a test server (`config.json` has `TESTINGguildId` and `TESTINGdriveLogsChannelId` for this), and test new actions on a test Shared Drive with test accounts. Don't run a local copy against the production channel while the server copy is running, or alerts can be posted twice.
{% endhint %}

### Where the code is

| File | What it does |
| --- | --- |
| `src/watcher.ts` | The poll loop: reads the audit log, **filters out internal and non-new shares and anything outside the watched drives**, posts alerts |
| `src/google/reports.ts` | Reads Drive audit events and decides what counts as a new grant |
| `src/discord/alert.ts` | Builds the alert message and its buttons |
| `src/discord/buttons.ts` | **Handles button clicks**: revoke, add to general, make temporary |
| `src/discord/permissions.ts` | Who may run `/audit`, `/add` and click buttons |
| `src/discord/commands/` | Slash command definitions (`definitions.ts`) and handlers |
| `src/audit.ts` | The full-drive scan behind `/audit`, and its CSV |
| `src/google/drive.ts`, `groups.ts` | Removing permissions, walking files, adding group members |
| `src/config.ts` | Loads and validates `config.json` and `.env` |
| `src/db.ts` | The database collections |

* Ship new actions as read-only first, the same way the original bot was built.
* Open a PR rather than pushing straight to `main`, since merging deploys.

## Moving to a new server

1. Install Docker on the new server.
2. Copy over the deploy folder: `docker-compose.yml`, `.env`, `secrets/service-account.json` and **all of `data/`**.
3. Update the `DEPLOY_*` secrets in GitHub to point at the new server.
4. Stop the bot on the old server, then run **Actions → Deploy → Run workflow**.

Don't run both copies at once, or alerts get posted twice.

## Troubleshooting

| Problem | Check |
| --- | --- |
| No alerts at all | Run `/info`. If the bot doesn't answer, it isn't running: check the last deploy and `docker compose logs drivebot`. If **Last poll** is old, look in the logs for `[watcher] poll failed`. A 401 or 403 there usually means the service account key or its delegation broke |
| An alert arrived late | Usually normal. The bot polls every `pollIntervalMinutes` (currently 1), but Google's audit log can lag by several minutes or more |
| A button or command says you can't use it | The user needs **Manage Server** or a role in `managerRoleIds` |
| A lead can't see `/audit` at all | Discord hides `/audit` from anyone without **Manage Server** by default. Allow the leadership roles under **Server Settings → Integrations → the bot → /audit** |
| A button does nothing or errors | Check the bot's logs. If `data/` was lost, buttons on old alerts no longer work |
| Slash commands are missing | They're registered every time the container starts. Look in the logs for `Slash command registration failed` |
| Bot exits right after starting | Read the first lines of the logs. `Invalid .env` or `Invalid config.json` names the exact field that's wrong |
| "Add to temporary access" worked but access never expired | Check the temporary-access Apps Script project (`secretary@purduesolar.org`). It isn't part of this repo |
