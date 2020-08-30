## Description
Set the angle of the barn door attached to the Rect Light.

## Syntax
```Lua
lr.SetBarnDoorAngle(lightid, angle)
```

### Parameters
- **lightid**

  The light identifier.
- **angle**

  The angle of the barn door.


### Return Value
- Returns **true** on success.

## Exemple
```Lua
lr = ImportPackage("lightstreamer")

function OnPackageStart()
	local light = lr.CreateLight("SPOTLIGHT", 126016.046875, 81475.203125, 1550.0)
	lr.SetBarnDoorAngle(lightid, 30)
end
AddEvent("OnPackageStart", OnPackageStart)
```