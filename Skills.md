## AdjustStaminaOffset(client, offset)
Adjusts a player's current stamina offset amount. This is called when the player's stamina is about to be changed; every `0.25` seconds on the server, and every frame on the client.

### Parameters
**client** - client Player whose stamina is changing

**offset** - how much is it changing by

### Functionality 
Amount the stamina is changing by. This can be a positive or negative number depending if they ar exhausting or regaining stamina

### EXAMPLE USAGE
```lua
function MODULE:AdjustStaminaOffset(client, offset)
    return offset * 2  -- Drain/Regain stamina twice as fast.
end
```


## AdjustStaminaOffsetRunning(client, offset)
Adjusts a running player's stamina offset amount. This is called when the player's stamina is about to be changed and he is running; every `0.25` seconds on the server, and every frame on the client.

### Parameters
**client** - client Player whose stamina is changing

**offset** - how much is it changing by
### Functionality 
Amount the stamina is changing by. This can be a positive or negative number depending if they ar exhausting or regaining stamina

### EXAMPLE USAGE
```lua
function MODULE:AdjustStaminaOffsetRunning(client, offset)
    return offset * 2  -- Drain stamina twice as fast when running.
end
```

## AdjustStaminaRegeneration(client, offset)
Adjusts a running player's stamina offset amount. This is called when the player's stamina is about to be changed and he is running; every `0.25` seconds on the server, and every frame on the client.

### Parameters
**client** - client Player whose stamina is changing

**offset** - how much is it changing by
### Functionality 
Amount the stamina is changing by. This can be a positive or negative number depending if they ar exhausting or regaining stamina

### EXAMPLE USAGE
```lua
function MODULE:AdjustStaminaRegeneration(client, offset)
    return offset * 5  -- Regain stamina five times as fast when running.
end
```

# [Module Location](https://github.com/bleonheart/Lilia/tree/2.0/lilia/modules/skills)
