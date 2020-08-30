## Description
Detach an already attached object.

## Syntax
```Lua
lr.SetLightAttenuationRadius(lightid, radius)
```

### Parameters
- **lightid**

  The light identifier.
- **radius**

### Return Value
- Returns **true** on success.

## Exemple
```Lua
lr = ImportPackage("lightstreamer")

lr = ImportPackage("lightstreamer")

function cmd_detachlight(player, lightid)
        if lightid == nil then return end
        if lr.IsAttachedLight(lightid) then
		lr.SetLightDetached(lightid)
		AddPlayerChat(player, "light has been detached")
	end	
end
AddCommand("light", cmd_detachlight)
```
