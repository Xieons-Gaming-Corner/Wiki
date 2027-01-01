# `/pokemon_go_raid_host`

Posts a Pokémon GO raid hosting announcement.

**Who can use it:** Authorized raid hosts only

**Category:** Pokémon GO

## Usage

```
/pokemon_go_raid_host mode:<mode> minutes_until_hatch_or_start:<minutes_until_hatch_or_start> [boss_dex_number] [load_players_from_raid_id] [load_players_from_previous_post]
```

## Options

| Option | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | Choice | Yes |  | Choose whether the raid is still unrevealed or already active. Choices: Future raid - boss unknown, Raid active - boss known. |
| `minutes_until_hatch_or_start` | Number, 0 to 180 | Yes |  | How many minutes from now until the raid hatches or becomes active. |
| `boss_dex_number` | Text | No |  | National Dex number for the raid boss. Required for active mode. |
| `load_players_from_raid_id` | Number | No |  | For active mode, load players from a previous future raid ID. |
| `load_players_from_previous_post` | True/False | No | `False` | For active mode, load players from the most recent future raid post. |

## Details

- `Future raid - boss unknown` posts an announcement with Join buttons. Do not give a boss number.
- `Raid active - boss known` needs `boss_dex_number` and shows the boss art, with a Cancel button.
- In active mode you can load players from an earlier future raid, by raid ID or from the most recent post (not both).
- The post also has a button to mark the raid finished.

---

[All commands](README.md) · [Bot overview](https://github.com/Xieons-Gaming-Corner/Wiki/wiki/%23-Xieons_Gaming_Corner-%E2%80%90-XGC%27s-In-House-Discord-Bot)
