# `/timeout`

Times a member out.

**Who can use it:** Intended for Admin, DevOps and Xieon

**Category:** Moderation

## Usage

```
/timeout user:<user> duration:<duration> unit:<unit> [dm_user] [anonymize_staff]
```

## Options

| Option | Type | Required | Default | Notes |
|---|---|---|---|---|
| `user` | Member | Yes |  | User to timeout |
| `duration` | Number | Yes |  | Length of the timeout (e.g., 29) |
| `unit` | Text | Yes |  | Unit of time (e.g., minutes, hours, days) Choices: Minutes, Hours, Days. |
| `dm_user` | True/False | No | `False` | DM the user with timeout details (default: False) |
| `anonymize_staff` | True/False | No | `False` | Hide staff identity in logs/DM (default: False) |

## Details

- `unit` is minutes, hours or days. Anything over 28 days is capped at 28 days.
- `dm_user` sends the member the details. `anonymize_staff` hides who issued it.
- You cannot time out yourself or anyone above the bot's role.

---

[All commands](README.md) · [Bot overview](https://github.com/Xieons-Gaming-Corner/Wiki/wiki/%23-Xieons_Gaming_Corner-%E2%80%90-XGC%27s-In-House-Discord-Bot)
