## Faction Example
```lua
FACTION.name = "Minecrafters"
FACTION.desc = "Surviving and crafting in the blocky world."
FACTION.isDefault = false
FACTION.color = Color(0, 255, 0)
FACTION.models = {"minecraft_model_1.mdl", "minecraft_model_2.mdl"}
FACTION.weapons = {"stone_sword", "iron_pickaxe"}
FACTION.pay = 50
FACTION.payTimer = 3600 
FACTION_MINECRAFTER = FACTION.index
```
## Faction Variables
- **FACTION.name**: The name of your faction.

- **FACTION.desc**: A description or lore for your faction.

- **FACTION.isDefault**: Indicates whether this is the default faction. Set to true if it's the default faction; otherwise, set to false. Using isDefault removes the need for a whitelist.

- **FACTION.color**: (Optional) The color associated with your faction. This can be used for faction-specific coloring or theming.

- **FACTION.models**: Models that players in this faction can use. These are the character models available to faction members.

- **FACTION.weapons**: (Optional) Weapons that players in this faction can use. This can include weapon IDs or references to the weapons available to faction members.

- **FACTION.pay**: (Optional) The payment amount associated with the faction. This represents any in-game currency or rewards tied to being a member of this faction.

- **FACTION.payTimer**: (Optional) The timer or schedule for payments. Specify the interval in seconds for payments to occur. For example, if payments are made every 30 minutes, set this value to 1800 (30 minutes * 60 seconds).

- **FACTION.limit**: (Optional) The limit of players in this faction at a given time. This restricts how many players can be members of this faction simultaneously.

- **FACTION.index**: The Unique ID (UniqueID) of the faction. This is a unique identifier used to distinguish this faction from others. It corresponds to a Garry's Mod team index or identifier.

