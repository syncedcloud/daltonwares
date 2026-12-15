# Dalton County Residency Bot - Setup

## What it does
Every 30s the bot checks the Roblox group's pending join requests:

| Applicant's inventory | Roblox action | Discord embed |
|---|---|---|
| Public  | Accept + give **Resident** role | Residency - Outcome: **Granted** (green) |
| Private | Accept + give **State Terrorist** role (or just decline if `RESIDENCY_REJECT_MODE=decline`) | Residency - Outcome: **Rejected** (red) |

## 1. Roblox API key (the "Roblox token")
1. Log into the Roblox account that will act as the bot. It must be in the group with a role that has
   **Accept join requests** and **Manage lower-ranked member ranks**, and that role must rank ABOVE
   Resident and State Terrorist.
2. Creator Hub -> Groups -> your group -> **Credentials** -> Create API key.
   (If the group has no Credentials page, the account needs the "Create API keys" group permission.)
3. Add API system **Groups** with scopes `group:read` and `group:write`.
4. Leave IP restriction as `0.0.0.0/0` (Railway IPs change). Copy the key.

## 2. Discord
Use the existing bot token. Create a channel for results and copy its ID (Developer Mode -> right click -> Copy Channel ID).
The bot needs View Channel, Send Messages, Embed Links there.

## 3. Railway variables
```
DISCORD_TOKEN=...
CLIENT_ID=...
ROBLOX_API_KEY=...
ROBLOX_GROUP_ID=<number from roblox.com/groups/NUMBER/...>
RESIDENCY_CHANNEL_ID=...
RESIDENT_ROLE=Resident            # name or id, optional
TERRORIST_ROLE=State Terrorist    # name or id
RESIDENCY_REJECT_MODE=rank        # or decline
RESIDENCY_DRY_RUN=true            # FIRST run: only logs. Set to false to go live.
```
Add a **PostgreSQL** plugin in Railway (it auto-injects `POSTGRES_URL`/`DATABASE_URL`), or the bot runs in
in-memory mode, which is fine for residency alone.

Deploy: push this folder to GitHub -> Railway -> New Project -> Deploy from GitHub repo (it uses the included Dockerfile).

## 4. Check the logs
On startup you will see every group role with its name and id, then
`[residency] running for group ...`. In dry-run you will see `inventory PUBLIC/PRIVATE` lines. When happy, set `RESIDENCY_DRY_RUN=false`.

## Troubleshooting
- `401/403` -> key missing `group:write`/`group:read`, or the key's owner lacks group permissions.
- `assignRole failed` -> bot account's role does not outrank the target role.
- Nothing happens -> group must have "approval required" on so join requests exist.
