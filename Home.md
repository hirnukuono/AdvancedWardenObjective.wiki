# Quickstart Guide
Welcome to the AdvancedWardenObjective wiki! AWO (ah-woo) adds over 50 new events for you to use in your levels, among other features. This wiki assumes that you are familiar with how warden events, world event objects/triggers, and JSON deserialization works. If you have not worked with datablocks or used warden events, [click here](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Quickstart-%E2%80%90-Warden-Events)! This mod is a fork of Flowaria's AWO_Testing and is primarily maintained by Amorously.

AWO doesn't have any custom files of its own: its events are valid anywhere in standard or custom datablocks where vanilla warden events can be executed as well as any "EventsOnTrigger". The OG AWO events start at [Type 10000 (10k)](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)); events made by Amorously start at [Type 20000 (20k)](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)).

## LocaleText
Any field with a LocaleText type accepts both a TextDB id, string, and [PartialData](https://thunderstore.io/c/gtfo/p/Flowaria/MTFO_Extension_PartialData/) string guid. Note that Hirnu's fork of PartialData does not support string guids in AWO.

## Fallbacks
A "fallback" is a function which returns the first non-default value between two fields, is there are any. Fallbacks check the nested value first (priority), then check the top-level/general field. There may be a warning log if both fields are default values for their type. These were implemented for the following reasons: some older AWO events had redundant nested fields and to support backwards compatibility while preferring general fields. For some events with a List type, a fallback may be used to apply general fields to each nested field.

## Global Index
This wiki may refer to something called a "global index" or "GlobalZoneIndex", which just is the DimensionIndex, Layer, and LocalIndex plus (optionally) an Area and/or InstanceIndex.

# WEE_EventData
Despite appearing quite similiar to vanilla events, AWO events have their own unique fields and properties. The code block below contains all general fields that are accepted in most AWO events.
```json
{
  "Type": 10000,
  "Condition": {
    "ConditionIndex": -1,
    "IsTrue": false
  },
  "Trigger": 0,
  "ChainPuzzle": 0,
  "UseStaticBioscanPoints": false,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "Delay": 0.0,
  "Duration": 0.0,
  "WardenIntel": 0,
  "SoundID": 0,
  "SoundSubtitle": 0,
  "DialogueID": 0,
  "Count": 0,
  "Enabled": true,
  "SpecialBool": false,
  "SpecialNumber": -1,
  "SpecialText": 0,
  "WorldEventObjectFilter": "",
  "SubObjective": {
    "DoUpdate": false,
    "CustomSubObjectiveHeader": 0,
    "CustomSubObjective": 0
  },
  "Fog": {
    "DoUpdate": false,
    "FogSetting": 0,
    "FogTransitionDuration": 0,
  }
```

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Type**
The type of AWO event.
- Type: WEE_Type (enum)

**Condition**
As vanilla, a boolean variable to determine if an event may execute. *Note that AWO checks Conditions AFTER Delay.*
- Type: WorldEventConditionPair

**ConditionIndex**
If -1, don't use any conditons for this event. Cannot be greater than 15.
- Type: int
- Default: -1

**IsTrue**
This is the value the condition must be for the event to execute.
- Type: bool
- Default: false

**Trigger**
*Use with caution!* Effects when an event will execute, such as in reactor startup or terminal command.
- Type: eWardenObjectiveEventTrigger (enum)
- Default: 0
- Accepted Values
  - None = 0
  - OnStart = 1
  - OnMid = 2
  - OnEnd = 3

**ChainPuzzle**
Used in terminal commands to spawn a chained puzzle. 
- Type: uint
- Default: 0

**UseStaticBioscanPoints**
Related to ChainPuzzle for geomorphs which have scan aligns built in.
- Type: bool
- Default: false

**DimensionIndex**
Part of the global index... the dimension.
Type: eDimensionIndex (enum)
Default: 0

**Layer**
Part of the global index... the layer.
- Type: LG_LayerType (enum: byte)
- Default: 0

**LocalIndex**
Part of the global index... the zone.
- Type: eLocalZoneIndex (enum)
- Default: 0

**Position**
Used in some events which have use a position.
- Type: Vector3
- Default: (0, 0, 0)

**WardenIntel**
Display warden intel if not empty.
- Type: LocaleText

**SoundID**
Play a (global) sound event.
- Type: uint
- Default: 0

**SoundSubtitle**
Show subtitles if there is a sound event.
- Type: LocaleText

**DialogueID**
Play a player dialogue event.
- Type: uint
- Default: 0

**Count**
Used in some events as a value to apply.
- Type: int
- Default: 0

**Enabled**
Used in some events as a boolean. Default is true, which is different from vanilla!
- Type: bool
- Default: true

**SpecialBool**
Unused.
- Type: bool
- Default: false

**SpecialNumber**
Used in some events as another value.
- Type: int
- Default: -1

**SpecialText**
Used in some events as text.
- Type: LocaleText

**WorldEventObjectFilter**
Proxies SpecialText. Can be used in some events which also use Position. The world event object must exist in the level and be enabled.
- Type: string

**SubObjective**
Legacy code. Should add a custom subobjective if DoUpdate is true? But it's recommended to use the vanilla event equivalent instead.
- Type: WEE_SubObjectiveData

**CustomSubObjectiveHeader/CustomSubObjective**
Same as vanilla, but type is LocaleText instead.
- Type: LocaleText

**Fog**
Legacy code. Should change the fog if DoUpdate is true. But it's recommended to use the vanilla event equivalent instead.
- Type: WEE_UpdateFogData

</details>

# Misc
## Custom Success Screens
AWO adds support for custom success screens. This wiki won't go into how to make them, but to use them simply add the prefab path to RundownDB's `SpecialOverrideData` -> `CustomSuccessScreen` for the level. Or use the [SetSuccessScreen](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#setsuccessscreen) event.

## Bug Fixes
- Fixes a vanilla bug where WardenObjectiveDB's `EventsOnGotoWinTrigger` set to 1 (WhenExitScanMakesProgress) did not reset on level cleanup.