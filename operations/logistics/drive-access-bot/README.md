---
description: Discord bot that flags external shares on PSR's Shared Drives
---

# Drive Access Bot

The Drive Access Bot watches PSR's Google Shared Drives. Whenever someone gives an outside (non-`@purduesolar.org`) email access to a file or folder, it posts an alert in `#drive-bot` on Discord. A lead can then fix it from Discord with one click.

Built by Mihir Garg (Logistics Director) in Fall 2026 as a VIP project.

## Why it exists

PSR has more than half a terabyte of files, going back to 1993. Our policy is that all access goes through Google Groups (`general@` and `temporary@`). In practice, leads often shared folders directly with outside emails. Nobody tracked those shares, so people kept access long after they left the team. One person with the wrong permissions could delete or leak files we can't get back.

The bot enforces the group policy automatically. It catches each violation when it happens, so we don't find it months later.

<figure><img src="../../../.gitbook/assets/drive-access-bot-flow.png" alt="Shared Drives, the audit log, the bot, Google APIs and Discord, and how they connect"><figcaption><p>How the bot connects to Google and Discord</p></figcaption></figure>

## What each alert shows

* The file or folder that was shared
* The outside email that got access
* The PSR member who shared it
* The drive and the role they were given
* Three buttons: **Add to general@**, **Make temporary** and **Revoke access**

## Pages

* [Using the Bot](using-the-bot.md): for leadership. What to do when an alert comes in, and how to add people to the drive the right way.
* [How It Works](how-it-works.md): the design and why it was built this way.
* [Maintaining the Bot](maintaining-the-bot.md): for the next Logistics Director. Hosting, deployment, credentials and how to change the bot.
