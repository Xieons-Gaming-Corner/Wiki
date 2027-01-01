# `/send_embed`

Sends a custom embed to a channel.

**Who can use it:** Admin role

**Category:** Roles and Server Management

## Usage

```
/send_embed channel:<channel> message:<message> [title] [color] [thumbnail] [image] [field1_name] [field1_value] [field2_name] [field2_value]
```

## Options

| Option | Type | Required | Default | Notes |
|---|---|---|---|---|
| `channel` | Channel | Yes |  | The channel to send the embed to |
| `message` | Text | Yes |  | The message to include in the embed |
| `title` | Text | No | `XGC Announcement` | The title of the embed (default: XGC Announcement) |
| `color` | Text | No | `#0000FF` | The color of the embed in hex (e.g., #FF0000 for red, default: blue) |
| `thumbnail` | Text | No |  | URL for the thumbnail image (optional) |
| `image` | Text | No |  | URL for the embed image (optional) |
| `field1_name` | Text | No |  | Name of the first custom field (optional) |
| `field1_value` | Text | No |  | Value of the first custom field (optional) |
| `field2_name` | Text | No |  | Name of the second custom field (optional) |
| `field2_value` | Text | No |  | Value of the second custom field (optional) |

## Details

- `color` is a hex code (default `#0000FF`). Title, thumbnail, image and two extra fields are optional.

---

[All commands](README.md) · [Bot overview](https://github.com/Xieons-Gaming-Corner/Wiki/wiki/%23-Xieons_Gaming_Corner-%E2%80%90-XGC%27s-In-House-Discord-Bot)
