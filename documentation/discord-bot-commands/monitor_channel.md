# `/monitor_channel`

Watches a channel and tells you if it stays quiet.

**Who can use it:** Admin role

**Category:** Roles and Server Management

## Usage

```
/monitor_channel channel:<channel> timeout_minutes:<timeout_minutes>
```

## Options

| Option | Type | Required | Default | Notes |
|---|---|---|---|---|
| `channel` | Channel | Yes |  |  |
| `timeout_minutes` | Number | Yes |  |  |

## Details

- If there is no activity for `timeout_minutes`, you get a private alert. One channel is watched at a time.

---

[All commands](README.md) · [Bot overview](https://github.com/Xieons-Gaming-Corner/Wiki/wiki/%23-Xieons_Gaming_Corner-%E2%80%90-XGC%27s-In-House-Discord-Bot)
