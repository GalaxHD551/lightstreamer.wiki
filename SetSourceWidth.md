
## Description
Set the extent of the Rect Light along its local Y axis.

## Syntax
```Lua
lr.SetSourceWidth(lightid, width)
```

### Parameters
- **lightid**

  The light identifier.
- **width**

  The width of the source.


### Return Value
- Returns **true** on success.

## Exemple
```Lua
lr = ImportPackage("lightstreamer")

function OnPackageStart()
	local door = CreateDoor(1, 126016.046875, 81475.203125, 1550.0, 30)
	local x, y, z = GetDoorLocation(door)
	local light = lr.CreateLight("RECTLIGHT", x, y, z + 50)
	lr.SetSourceWidth(light, 135)
end
AddEvent("OnPackageStart", OnPackageStart)
```