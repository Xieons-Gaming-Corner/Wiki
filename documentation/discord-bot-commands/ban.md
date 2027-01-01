# `/ban`

Bans a user by Discord User ID, including users who already left.

**Who can use it:** Admin role

**Category:** Moderation

## Usage

```
/ban user_id:<user_id> [reason] [anonymous] [dm_user] [appeal_eligible]
```

## Options

| Option | Type | Required | Default | Notes |
|---|---|---|---|---|
| `user_id` | Text | Yes |  | Discord User ID to ban |
| `reason` | Text | No | `No reason provided` | Reason for the ban |
| `anonymous` | True/False | No | `False` | Whether to hide the moderator's identity |
| `dm_user` | True/False | No | `True` | Whether to DM the user about the action |
| `appeal_eligible` | Text | No | `Appeal eligible` | Appeal status, instructions, or case notes |

## Details

- `dm_user` is on by default. `anonymous` hides the moderator.
- `appeal_eligible` is free text for appeal status or case notes.
- The action is logged. There is no automatic unban.
- You cannot ban yourself or the server owner.

---

[All commands](README.md) · [Bot overview](https://github.com/Xieons-Gaming-Corner/Wiki/wiki/%23-Xieons_Gaming_Corner-%E2%80%90-XGC%27s-In-House-Discord-Bot)
