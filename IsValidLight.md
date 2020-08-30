## Description
Check if the specified object is valid or not.

## Syntax
```Lua
lr.IsValidLight(lightid)
```

### Parameters
- **lightid**

  The light identifier.

### Return Value
- Returns true if the light exists.

## Exemple
```Lua
lr = ImportPackage("lightstreamer")

function cmd_light(player)
	local x, y, z = GetPlayerLocation(player)
        lightid = lr.CreateLight("POINTLIGHT", x, y, z)
        Delay(function()
                if lr.IsvalidLight(lightid) then
        		lr.DestroyLight(lightid)
			AddPlayerChat(player, "The light was deleted")
		end
	end, 1500)
	
end
AddCommand("light", cmd_light)
AddCommand("light", cmd_light)
```