## Description
To stop [SetLightRandomLoopColor](https://github.com/GalaxHD551/lightstreamer/wiki/SetLightRandomLoopColor) of a light.

## Syntax
```Lua
lr.StopLightRandomLoopColor(lightid)
```

### Parameters
- **lightid**

  The light identifier.

### Return Value
- Returns **true** on success.

## Exemple
```Lua
lr = ImportPackage("lightstreamer")

function cmd_stoplight(player, lightid)
       if lightid == nil then return false end
       lr.StopLightRandomLoopColor(lightid)
end
AddCommand("light", cmd_stoplight)
```