# `/streaming_announcement`

Announces a stream for YouTube, Twitch or X in a chosen channel.

**Who can use it:** Authorized XGC staff

**Category:** Streaming and Social Posting

## Usage

```
/streaming_announcement platform:<platform> channel:<channel> message:<message> game:<game>
```

## Options

| Option | Type | Required | Default | Notes |
|---|---|---|---|---|
| `platform` | Text | Yes |  | Streaming platform (YouTube, Twitch, or X) Choices: YouTube, Twitch, X. |
| `channel` | Channel | Yes |  | Channel to post the announcement |
| `message` | Text | Yes |  | Custom message for the announcement |
| `game` | Text | Yes |  | What you're streaming (e.g., Minecraft) |

## Details

- `message` is limited to 500 characters and `game` to 100.
- **Known issue:** the permission check in the current code fails, so this command returns an error until it is fixed.

---

[All commands](README.md) · [Bot overview](https://github.com/Xieons-Gaming-Corner/Wiki/wiki/%23-Xieons_Gaming_Corner-%E2%80%90-XGC%27s-In-House-Discord-Bot)
