## Description
To stop [SetLightLoopRotation](https://github.com/GalaxHD551/lightstreamer/wiki/SetLightLoopRotation) of the given light.

## Syntax
```Lua
lr.StopLightLoopRotation(lightid)
```

### Parameters
- **lightid**

  The light identifier.

### Return Value
- Returns **true** on success.

## Exemple
```Lua
lr = ImportPackage("lightstreamer")

function cmd_stoprotate(player, lightid)
        if lightid == nil then return end
        StopLightLoopRotation(lightid)
	AddPlayerChat(player, "rotation has been stoped for these light.")
end
AddCommand("light", cmd_stoprotate)
```