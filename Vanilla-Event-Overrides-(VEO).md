Similiar to how AWO intercepts events with a WEE_Type, this feature adds some additional behavior for a few vanilla warden events.

VEO checks if any of the supported events have populated, non-default fields for these events, and interceptes them. These events previously did not use the DimensionIndex or Position or Count fields, respectively, but if for some reason you were using them it might retroactively cause unintended behavior.

# List of VEOs
## AllLightsOff
```json
{
  "Type": 3,
  "DimensionIndex": 0
}
```
**DimensionIndex**\
Turn off all lights in the specified dimension, by default dimension 0.

## AllLightsOn
```json
{
  "Type": 4,
  "DimensionIndex": 0
}
```
**DimensionIndex**\
Turn on all lights in the specified dimension, by default dimension 0.

## PlaySound
```json
{
  "Type": 5,
  "SoundID": 0,
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  }
}
```
**Position**\
If not default value, play non-global sounds from position.

## SpawnEnemyOnPoint
```json
{
  "Type": 16,
  "EnemyID": 0,
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "Count": 0,
  "Enabled": false
}
```
**Position**\
If not default value, spawn enemies from position. Note: must be on, above, or below valid nav mesh to spawn.

**Count**\
Spawn X number of enemies, if not 0.
