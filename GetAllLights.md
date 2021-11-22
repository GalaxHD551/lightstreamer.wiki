## Description
Returns all lights into a table.

## Syntax
```Lua
lr.GetAllLights()
```

### Parameters
This function has no parameter

### Return Value
- A table containing all lights'id.

## Exemple
```Lua
lr = ImportPackage("lightstreamer")

AddEvent("OnPlayerSpawn", function(player)
	for key, value in pairs(lr.GetAllLights) do
		SetLightIntensity(v, 100000)
	end
end)
```