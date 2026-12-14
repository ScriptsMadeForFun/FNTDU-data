# FNTD Unleashed data

Shared game data as JSON.

| File | Contents |
|---|---|
| `units.json` | Unit stats, passives, images, rarity and upgrades |
| `items.json` | Item names, rarity, images and descriptions |
| `images.json` | Icons for currencies, items and presents |
| `presents.json` | Presents, their icons and drop chances |
| `daily-rewards.json` | Daily, group and advent calendar rewards |
| `gift-rewards.json` | Playtime gifts |
| `titles.json` | Titles and their colours |
| `shop.json` | Shop, present merchant and Christmas shop contents |
| `quests.json` | Normal, clan and Christmas quests |
| `season-pass.json` | Season, military and Christmas pass rewards |

## Formats

- Images are Roblox asset IDs (`rbxassetid://...`).
- Colours are `[red, green, blue]`, from 0 to 255.
- Drop chances in `presents.json` are weights: a unit's chance is its weight divided by the total of all weights in that present.
- Rewards written as text are `Type_Amount` or `Type_Name_Amount`, for example `Tokens_50000` or `Present_Epic_5`. Christmas pass rewards are objects with `Type`, `Name` and `Amount`.
- Unit damage values include the minimum damage-per-second scaling for Apex and Ultimate units. They do not include enchants or boosts.
