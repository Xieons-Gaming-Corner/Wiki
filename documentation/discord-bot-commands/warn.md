# `/warn`

Issues a warning to a user.

**Who can use it:** Admin role

**Category:** Moderation

## Usage

```
/warn user:<user> reason:<reason> [send_dm] [anonymous]
```

## Options

| Option | Type | Required | Default | Notes |
|---|---|---|---|---|
| `user` | User | Yes |  | The user to warn |
| `reason` | Text | Yes |  | The reason for the warning |
| `send_dm` | True/False | No | `True` | Send a DM to the user? (Default: True) |
| `anonymous` | True/False | No | `False` | Keep staff anonymous in DM? (Default: False) |

## Details

- The warning is recorded with an ID.
- `send_dm` (default True) DMs the user. `anonymous` hides the staff member in that DM.

---

[All commands](README.md) · [Bot overview](https://github.com/Xieons-Gaming-Corner/Wiki/wiki/%23-Xieons_Gaming_Corner-%E2%80%90-XGC%27s-In-House-Discord-Bot)
