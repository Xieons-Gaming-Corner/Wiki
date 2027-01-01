# `/backupchannel`

Saves the messages of a channel or thread to a text file.

**Who can use it:** Manage Channels permission

**Category:** Roles and Server Management

## Usage

```
/backupchannel [channel] [destination] [thread_id]
```

## Options

| Option | Type | Required | Default | Notes |
|---|---|---|---|---|
| `channel` | Channel or thread | No |  | Optional text channel or thread to back up |
| `destination` | Channel | No |  | Optional destination channel to send the backup file to |
| `thread_id` | Text | No |  | Optional thread ID, useful for archived threads |

## Details

- With no option it backs up the current channel. Use `thread_id` for archived threads.
- `destination` chooses where the file is sent.

---

[All commands](README.md) · [Bot overview](https://github.com/Xieons-Gaming-Corner/Wiki/wiki/%23-Xieons_Gaming_Corner-%E2%80%90-XGC%27s-In-House-Discord-Bot)
