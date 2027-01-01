# `/reactionrole`

Binds a role to a reaction on a message.

**Who can use it:** Intended for staff

**Category:** Roles and Server Management

## Usage

```
/reactionrole channel:<channel> message_id:<message_id> emoji:<emoji> role:<role>
```

## Options

| Option | Type | Required | Default | Notes |
|---|---|---|---|---|
| `channel` | Channel | Yes |  | Channel where the message is |
| `message_id` | Text | Yes |  | The ID of the message to react to |
| `emoji` | Text | Yes |  | The emoji to use for the role toggle |
| `role` | Role | Yes |  | The role to assign when users react |

## Details

- Give the channel, message ID, emoji and role.
- Roles with administrator or management permissions, and protected XGC roles, cannot be bound.

---

[All commands](README.md) · [Bot overview](https://github.com/Xieons-Gaming-Corner/Wiki/wiki/%23-Xieons_Gaming_Corner-%E2%80%90-XGC%27s-In-House-Discord-Bot)
