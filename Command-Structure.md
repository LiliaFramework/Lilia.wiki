## Command Example

```lua
lia.command.add(
    "charsetskin",
    {
        adminOnly = true,
        privilege = "Change Skin",
        syntax = "<string name> [number skin]",
        onRun = function(client, arguments)
            local skin = tonumber(arguments[2])
            local target = lia.command.findPlayer(client, arguments[1])
            if IsValid(target) and target:getChar() then
                target:getChar():setData("skin", skin)
                target:SetSkin(skin or 0)
                client:notifyLocalized("cChangeSkin", client:Name(), target:Name(), skin or 0)
            end
        end
    }
)
```
[View source »](https://github.com/bleonheart/Lilia/blob/b06ee3ea18174334b78c14c26c9c1dd64d91b700/lilia/gamemode/commands/sv_character.lua#L201)
