---
description: Architecture and design decisions
---

# How It Works

## Flow

1. Google Workspace logs every Drive sharing event in the audit log.
2. Every minute, the bot pulls new sharing events from the **Admin SDK Reports API**. It uses a service account. Because the audit log can lag, each check re-reads the last 6 hours and skips events it has already handled.
3. It ignores shares with `@purduesolar.org` addresses and groups, and anything outside the two watched Shared Drives. Shares with any other email become alerts.
4. It posts each alert to `#drive-bot` on Discord.
5. When a lead clicks a button, the bot checks that they have a leadership role. Then it makes the change through the **Drive API** (removing the permission) and the **Directory API** (adding the person to `general@` or `temporary@`).
6. Every action is logged in the bot's database and posted in `#drive-bot`.

`/audit` uses the Drive API to scan both drives for shares that already exist. `/add` puts someone in a group directly, without anyone sharing a file.

## Design decisions

**Reports API, not the Drive API, for finding shares.** The Drive API can list who has access to a file, but not who gave it to them. The Reports API logs every sharing event along with the person who made it. The alert needs that name most of all, because the fix is usually teaching that person.

**Polling instead of push notifications.** Drive's audit log runs minutes behind anyway, so push notifications wouldn't make alerts noticeably faster. A one-minute poll is simpler and more reliable.

**Read-only alerts first, buttons second.** The bot has admin permissions over 30+ years of team data. It ran with read-only alerts first, so false positives could be checked before it was allowed to change anything. The audit script follows the same rule: report first, then fix.

**Role checks on every command.** Channel permissions alone aren't trusted. Every button and slash command checks for a leadership role.

**Everything is logged.** A bot with admin access needs a record of who did what.

**Reuses the temporary-access system.** "Add to temporary access" doesn't build its own expiration. It puts the person in `temporary@`, so the existing Apps Script automation (time-limited access, automatic removal, digest emails) handles the rest.

**An always-on server, not Apps Script.** The bot keeps a live connection to Discord so it can answer button clicks and slash commands right away, and polls Google on a timer. Apps Script runs only in short bursts and can't hold that connection. The server runs the bot in Docker, and every merge to `main` redeploys it.

## Systems it touches

* **Google Workspace:** the Shared Drives, the `general@` and `temporary@` groups, and the Admin Console
* **The temporary-access Apps Script project** (owned by `secretary@purduesolar.org`)
* **PSR Discord:** the `#drive-bot` channel and the leadership roles
