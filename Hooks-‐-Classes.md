# Modules
# Factions
# Classes
## CLASS:onCanBe(client)
Whether or not a player can switch to this class.

### Parameters
**client** - Client that wants to switch to this class

### Returns 
**Bool** 

### Functionality 
Return true if the player is allowed to switch to this class

### EXAMPLE USAGE
```lua
function CLASS:onCanBe(client)
    return client:IsAdmin() -- only admins allowed in this class!
end
```

## CLASS:onSet(client)
Called when a character has joined this class.

### Parameters
**client** - Player who has joined this class.

### Functionality 
Allows you to run certain events on Class Join.

### EXAMPLE USAGE
```lua
function CLASS:onSet(client)
    client:SetModel("models/police.mdl") -- Sets Model to "models/police.mdl" whenever the client joins the class
end
```

## CLASS:onLeave(client)
Called when a character has left this class and has joined a different one.

### Parameters
**client** - Player who has left the class.

### Functionality 
Allows you to run certain events on Class Leave.

### EXAMPLE USAGE
```lua
function CLASS:onLeave(client)
    client:SetWalkSpeed(lia.config.WalkSpeed) -- Resets your WalkedSpeed to Lilia Default
    client:SetRunSpeed(lia.config.RunSpeed) -- Resets your RunSpeed to Lilia Default
    hook.Run("PlayerLoadout", client) -- Runs the PlayerLoadout Hook
end
```

## CLASS:onLeave(client)
Called when a character has left this class and has joined a different one.

### Parameters
**client** - Player who has left the class.

### Functionality 
Allows you to run certain events on Class Leave.

### EXAMPLE USAGE
```lua
function CLASS:onLeave(client)
    client:SetWalkSpeed(lia.config.WalkSpeed) -- Resets your WalkedSpeed to Lilia Default
    client:SetRunSpeed(lia.config.RunSpeed) -- Resets your RunSpeed to Lilia Default
    hook.Run("PlayerLoadout", client) -- Runs the PlayerLoadout Hook
end
```

