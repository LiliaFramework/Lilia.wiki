## FACTION:onGetDefaultName(client)
Called when the default name for a character needs to be retrieved (i.e., upon initial character creation).

### Parameters
- **client**: Client to get the default name for.

### Returns 
- **String**: Default name for the newly created character.

### Functionality 
Defines the default name for the newly created character.

### EXAMPLE USAGE
```lua
-- This will set their name as CT-XXXXXX where as those 6 numerals are random generated 
function FACTION:onGetDefaultName(client)
    return "CT-" .. math.random(111111, 999999)
end
```
[View source »](https://github.com/Lilia-Framework/Lilia/blob/b9842c1f947df8fb2357c533a4348030d26581c6/lilia/modules/core/teams/libraries/shared.lua#L12)
***
## FACTION:OnCharCreated(client, character)
Called when a character has been initially created and assigned to this faction.

### Parameters
- **client**: Client that owns the character.
- **character**: Character that has been created.

### Functionality 
Mostly used to add items/set values on character creation. 

### EXAMPLE USAGE
```lua
-- Adds a Fancy Suit Item To The Inventory
function FACTION:OnCharCreated(_, character)
    local inventory = character:getInv()
    inventory:add("fancy_suit")
end
```
[View source »](https://github.com/Lilia-Framework/Lilia/blob/b9842c1f947df8fb2357c533a4348030d26581c6/lilia/modules/frameworkui/mainmenu/netcalls/server.lua#L78)
***
## FACTION:onSpawn(client)
Called when a character in this faction has (re)spawned in the world.

### Parameters
- **client**: Client that has just spawned.

### Functionality 
To run certain functions on spawn. 

### EXAMPLE USAGE
```lua
FACTION.Health = 500 -- Defines that Faction HP
FACTION.Armor = 50 -- Defines that Faction Armor
function FACTION:onSpawn(client)
    client:SetMaxHealth(self.Health) -- Sets Faction Max HP to client
    client:SetHealth(self.Health) -- Sets Faction HP to client
    client:SetArmor(self.Armor) -- Sets Armor Max HP to client
    client:SetMaxArmor(self.Armor)  -- Sets Armor HP to client
end
```
[View source »](https://github.com/Lilia-Framework/Lilia/blob/b9842c1f947df8fb2357c533a4348030d26581c6/lilia/modules/core/teams/libraries/server.lua#L99)
***
## FACTION:onTransfered(character)
Called when a player's character has been transferred to this faction.

### Parameters
- **character**: Character that was transferred.

### Functionality 
Allows you to run functions on faction transfer.

### EXAMPLE USAGE
```lua
-- Sets your model as your FACTION.Model
function FACTION:onTransfered(character)
    character:setModel(table.Random(FACTION.models))
end
```
[View source »](https://github.com/Lilia-Framework/Lilia/blob/b9842c1f947df8fb2357c533a4348030d26581c6/lilia/modules/core/teams/commands/server.lua#L59)
