
```
function lia.anim.setModelClass(model, class)
    if not lia.anim[class] then error("'" .. tostring(class) .. "' is not a valid animation class!") end
    translations[model:lower()] = class
end
```


```
function lia.anim.getModelClass(model)
    model = string.lower(model)
    local class = translations[model]
    if class then return class end
    if model:find("/player") then
        class = "player"
    elseif string.find(model, "female") then
        class = "citizen_female"
    else
        class = "citizen_male"
    end

    lia.anim.setModelClass(model, class)
    return class
end

```