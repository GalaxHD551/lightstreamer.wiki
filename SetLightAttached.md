
## Description
Attaches a light to another entity.

## Syntax
```Lua
lr.SetLightAttached(lightid, attachtype, attachid[, x, y, z, rx, ry, rz, SocketName])
```

### Parameters
- **lightid**

  The light identifier from [CreateLight](https://github.com/GalaxHD551/lightstreamer/wiki/CreateLight).
- **attachtype**

  The [AttachType](https://dev.playonset.com/wiki/AttachType).
- **attachid**

  The identifier of the other entity you want to attach to.
- **x**

  Relative X location.
- **y**

  Relative Y location.
- **z**

  Relative Z location.
- **rx (optional)**

  Relative pitch rotation.
- **ry (optional)**

  Relative yaw rotation.
- **rz (optional)**

  Relative roll rotation.
- **SocketName (optional)**

  Socket where to attach to [PlayerBones](https://dev.playonset.com/wiki/PlayerBones) or [VehiclesBones](https://dev.playonset.com/wiki/VehicleBones) . Can be empty.

### Return Value
- Returns **true** on success, **false** on error.

## Exemple
```Lua
lr = ImportPackage("lightstreamer")

function cmd_light(player)
	local x, y, z = GetPlayerLocation(player)
        lightid = lr.CreateLight("POINTLIGHT", x, y, z)
        lr.SetLightAttached(lightid, ATTACH_PLAYER, player, -20, 0, -10, 90)
	
end
AddCommand("light", cmd_light)
```
