# `/serverdex_register`

Registers a Pokémon to one member's ServerDex.

**Who can use it:** ServerDex staff or Xieon

**Category:** Pokémon

## Usage

```
/serverdex_register member:<member> pokemon:<pokemon> [associated_role] [left_gradient] [right_gradient]
```

## Options

| Option | Type | Required | Default | Notes |
|---|---|---|---|---|
| `member` | Member | Yes |  | Server member to register the Pokémon for |
| `pokemon` | Text | Yes |  | Pokémon to register |
| `associated_role` | Role | No |  | Role associated with the Pokémon (optional) |
| `left_gradient` | Text | No | `FFFFFF` | 6-digit hex color code for left gradient (e.g., FF0000 or #FF0000) |
| `right_gradient` | Text | No | `FFFFFF` | 6-digit hex color code for right gradient (e.g., FF0000 or #FF0000) |

## Details

- Optionally link a role and set the two gradient colors as 6-digit hex codes.
- A Pokémon that member already has is not added twice.
- The member gets a DM when the entry is added.

---

[All commands](README.md) · [Bot overview](https://github.com/Xieons-Gaming-Corner/Wiki/wiki/%23-Xieons_Gaming_Corner-%E2%80%90-XGC%27s-In-House-Discord-Bot)
