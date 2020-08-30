
## Description
To stop [SetLightFlash](https://github.com/GalaxHD551/lightstreamer/wiki/SetLightFlash) of a given light

## Syntax
```Lua
lr.StopLightFlash(lightid)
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
        if lightid == nil then return end
        StopLightFlash(lightid)
	AddPlayerChat(player, "flash has been canceled")	
end
AddCommand("light", cmd_stoplight)
```