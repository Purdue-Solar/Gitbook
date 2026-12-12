---
description: For leadership. Handling alerts and adding people to the drive correctly
---

# Using the Bot

## When an alert comes in

The bot posts in `#drive-bot`. Each alert names the file or folder, the outside email that got access, the member who shared it, the drive, and the role they were given. Pick one of the three buttons:

| Button | What it does | Use it when |
| --- | --- | --- |
| **Add to general@** | Adds the person to `general@purduesolar.org` and removes the direct share. | They're a team member who should have normal drive access. |
| **Make temporary (temporary@)** | Adds the person to `temporary@purduesolar.org` and removes the direct share. Their access then expires on its own through the temporary-access system. | They need access for a while, e.g. a sponsor, a judge or a new recruit who hasn't finished safety training yet. |
| **Revoke access** | Removes the outside email's direct permission on that file or folder. | The share was a mistake, or the person shouldn't have access at all. |

The two group buttons only appear when the share went to a single person. Shares to a group, a whole domain or "anyone with the link" only get **Revoke access**.

Once you click, the alert turns green and shows what was done. If the person's access comes from a parent folder rather than this item, the bot can't revoke it here. It leaves the alert open and links the parent folder so you can fix it there.

Then tell the person who shared it how to do it correctly next time (see below).

{% hint style="info" %}
Only leadership can use the buttons, `/audit` and `/add`. The bot checks your Discord roles on every click, so being able to see the channel isn't enough. Every action is logged with the name of whoever clicked.
{% endhint %}

{% hint style="warning" %}
Alerts usually arrive **within minutes, not instantly**. The bot checks every minute, but Google's Drive audit log runs a few minutes behind, sometimes longer.
{% endhint %}

## Commands

| Command | Who | What it does |
| --- | --- | --- |
| `/audit` | Leadership | Scans both Shared Drives for access that breaks the policy, including shares made before the bot was running |
| `/add email:<address>` | Leadership | Adds someone to the right group without anyone sharing a file |
| `/info` | Anyone | Shows the watched drives, when the bot last checked, open alerts and uptime |
| `/ping` | Anyone | Checks that the bot is online |
| `/help` | Anyone | Lists the commands |

### Running an audit

`/audit` walks every file and folder in both Shared Drives and flags:

* direct shares with outside emails
* groups that aren't on the approved list
* "anyone with the link" shares
* shares with other domains

Each finding is posted as an alert with the same buttons. The bot posts at most 25 new alerts per run and skips anything that already has an open alert. It also attaches a CSV with every finding, so nothing is lost when there are more than 25. On a big drive the scan takes a while.

### Adding someone with `/add`

Run `/add email:someone@example.com`. The bot asks whether they've completed safety training:

* **Yes** adds them to `general@purduesolar.org`.
* **No** adds them to `temporary@purduesolar.org`.

Only you see the question. The result is posted in `#drive-bot`.

## Adding people to the drive the right way

**Don't share files or folders directly with people.** Add them to a group instead:

* **Team member:** add them to `general@purduesolar.org` with `/add`, or ask Logistics. Members need to finish the safety quiz and safety sheet first.
* **Anyone temporary** (sponsors, judges, outside collaborators, recruits): add them to `temporary@purduesolar.org` with `/add`, or ask Logistics. Their access expires automatically.

If you want to send one document to an outside person, share a **view-only link** or export a PDF. Don't add their email to the folder.

**TODO:** link the one-page leadership guide and say who to message for access requests.
