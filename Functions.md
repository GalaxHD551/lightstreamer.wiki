## Here the list of all usable functions

### Functions used by all lights types
- CreateLight(lighttype, x, y, z[, rx, ry, rz, color, intensity, streamradius])
- SetLightAttached(lightid, attachtype, attachid[, x, y, z, rx, ry, rz, SocketName])
- DestroyLight(lightid)
- IsValidLight(lightid)
- SetLightIntensity(lightid, intensity)
- SetIntensityUnits(lightid, intensity)
- SetLightColor(lightid, color)
- SetLightAttenuationRadius(lightid, radius)
- SetCastShadows(lightid, bEnable)
- SetLightStreamRadius(lightid, radius)
- SetLightDimension(lightid, dimension)
- GetLightDimension(lightid)
- SetLightLocation(lightid, x, y, z)
- GetLightLocation(lightid)
- GetAttachedLights(attach, id)
- IsAttachedLight(lightid)
- SetLightDetached(lightid)

- SetLightRandomLoopColor(lightid, interval)
- StopLightRandomLoopColor(lightid)
- SetLightLoopRotation(lightid, xAxis, yAxis, zAxis[, speed])
- StopLightLoopRotation(lightid)
- SetLightFlash(lightid, interval)
- StopLightFlash(lightid)

### Pointlight functions
- SetLightFalloffExponent(lightid, fallof)
- SetSoftSourceRadius(lightid, radius)
- SetSourceLength(lightid, lenght)
- SetSourceRadius(lightit, radius)

### Spotlight functions
- SetOuterConeAngle(lightid, degree)

### RectLight functions
- SetBarnDoorAngle(lightid, degree)
- SetBarnDoorLength(lightid, lenght)
- SetSourceHeight(lightid, height)
- SetSourceWidth(lightid, width)