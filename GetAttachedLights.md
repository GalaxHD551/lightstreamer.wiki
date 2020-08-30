## Description
This function gives you lights that are currently attached to an entity

## Syntax
```Lua
lr.GetAttachedLights(attachtype, id)
```

### Parameters
- **attachtype**

  The [AttachType](https://dev.playonset.com/wiki/AttachType).
- **id**

  The entity identifier.

### Return Value
- Returns a **table** of attached lights.

## Exemple
```Lua
lr = ImportPackage("lightstreamer")

AddEvent("OnPlayerEnterVehicle", function(playerid, vehicle, seat)
        local ALight = lr.GetAttachedLights(ATTACH_VEHICLE, vehicle)
	AddPlayerChat(player, "There are "..#ALight.." attached to that vehicle.")
        if #ALight > 0 then
                for k, v in pairs(ALight) do
                        lr.SetLightColor(v, RGB(0, 0, 255))
                end
        end 
end)
```