## Description
Set the units used for the intensity of the light.

## Syntax
```Lua
lr.SetLightIntensityUnits(lightid, ELightUnits)
```

### Parameters
- **lightid**

  The light identifier.
- **ELightUnits**

  The units to apply. Can be **Unitless**, **Candelas**, **Lumens**.

### Return Value
- Returns true on success.

## Exemple
```Lua
lr = ImportPackage("lightstreamer")

function cmd_light(player)
	local x, y, z = GetPlayerLocation(player)
        lightid = lr.CreateLight("POINTLIGHT", x, y, z)
        lr.SetLightIntensityUnits(lightid, Candelas)
	
end
AddCommand("light", cmd_light)
```