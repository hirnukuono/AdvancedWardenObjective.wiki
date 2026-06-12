# Quickstart Guide
Welcome to the AdvancedWardenObjective wiki! AWO (ah-woo) adds over 50 new warden events for you to use in your levels, among other features. This wiki assumes that you are familiar with how warden events, world event objects/triggers, and JSON deserialization works. If you have not worked with datablocks or used warden events, [click here](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Quickstart-%E2%80%90-Warden-Events)! This mod is a fork of Flowaria's AWO_Testing and is primarily maintained by Amorously.

AWO doesn't have any custom files of its own: its events are valid anywhere in standard or custom datablocks where vanilla warden events can be executed as well as any "EventsOnTrigger". Documentation for AWO events starts at [Type 10000 (10k)](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)); documentation for events made by Amorously starts at [Type 20000 (20k)](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)). Other AWO features can be found here ([TSL](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Terminal-Serial-Lookup-(TSL))) and here ([VEO](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Vanilla-Event-Overrides-(VEO))). Additional console logging can be toggled in AWO's BepInEx config file.

If you have a plugin with its own custom json, then you will need to add an [InjectLibConverter](https://github.com/GTFO-Modding/InjectLib/blob/master/InjectLib/JsonNETInjection/Supports/InjectLibConnector.cs) to your `JsonSerializerOptions` converters for it to acccept AWO events. If you're using [AmorLib](https://thunderstore.io/c/gtfo/p/Amorously/AmorLib/), then you can get that from either the [`InjectLib_Wrapper`](https://github.com/Amorously/AmorLib/blob/master/AmorLib/Dependencies/InjectLib_Wrapper.cs) or  [`JsonSerializerUtil`](https://github.com/Amorously/AmorLib/blob/master/AmorLib/Utils/JsonSerializerUtil.cs) class.

## Arrayable
An event with the `AllowArrayableGlobalIndex` flag in this wiki designates that you may optionally use a list for the DimensionIndex, Layer, and/or LocalIndex fields. Doing so will create a cloned instance of the event with the exact same parameters for each unique combination of global indices. Some nested class types have been changed to `Arrayable<T>` as of version 2.4.0, which also support either a single value or list of values. Vanilla events and other modded non-AWO events do not implicitly support arrayables. If you do need arrayable functionality for non-supported events, you can nest them in a NestedEvent.
```jsonc
{
  "Type": 10016, // SetLightDataInZone 
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": [0, 1, 2, 3, 5, 6, 7, 8, 9],
  "SetZoneLight": {
    "Type": "RevertToOriginal"
  }
}
```
```jsonc
{
  "Type": 20020, // SetTerminalLog
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "SetTerminalLog": [
    {
      "TerminalIndex": 0,
      "Type": "Add",
      "FileName": "MyCoolLog3.txt",
      "FileContent": "MyCoolPlugin3 is the most advanced mod ever written for the game GTFO.",
      "FileContentOriginalLanguage": 1,
      "AttachedAudioFile": 0,
      "AttachedAudioByteSize": 0,
      "PlayerDialogToTriggerAfterAudio": 0,
      "EventsOnFileRead": []
    },
    {
      "TerminalIndex": 0,
      "Type": "Add",
      "FileName": "secret.log",
      "FileContent": "The quick brown fox jumped over the lazy dog.",
      "FileContentOriginalLanguage": 1,
      "AttachedAudioFile": 0,
      "AttachedAudioByteSize": 0,
      "PlayerDialogToTriggerAfterAudio": 0,
      "EventsOnFileRead": []
    }
  ]
}
```
Furthermore, AWO events—and *only* AWO events—support arrayable conditions. This means that you could create a multi-conditioned event without having to nest it in a [NestedEvent](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#nestedevent). Note that a valid ConditionIndex is still 0-15. 
```jsonc
{
  "Type": 10013, // KillAllPlayers
  "Condition": [
    {
      "ConditionIndex": 0,
      "IsTrue": true
    },
    {
      "ConditionIndex": 5,
      "IsTrue": true
    }
  ]
}
```

## LocaleText
A field with the `LocaleText` type accepts both a TextDB id, string, and [PartialData](https://thunderstore.io/c/gtfo/p/Flowaria/MTFO_Extension_PartialData/) string guid. Note that Hirnu's (deprecated) fork of PartialData does not support string guids in AWO. 

## Fallbacks
A "fallback" is a function which returns the first non-default value between two fields, if there are any. Fallbacks check the nested value first (with priority), then check the top-level (or general) field. There may be a warning logged in the console if both fields are default values for their type. This function was implemented for the following reasons: some older AWO events have redundant, nested fields; and to support backwards compatibility while preferring general fields going forward. For example, the following two events are both valid:
```jsonc
{
  "Type": 10010, // Countdown
  "Duration": 10.0,
  "Countdown": {  
    "CanShowHours": true,
    "TitleText": 0,
    "TimerColor": "red",
    "EventsOnProgress": [],
    "EventsOnDone": []
  }
}
```
```jsonc
{
  "Type": 10010, // Countdown
  "Countdown": {  
    "Duration": 10.0,
    "CanShowHours": true,
    "TitleText": 0,
    "TimerColor": "red",
    "EventsOnProgress": [],
    "EventsOnDone": []
  }
}
```
For some events with a List type, a fallback may sometimes be used to apply general fields to each nested field without needing to individually specify them. 

## Global Index
You may see phrases such as "global index" or "GlobalZoneIndex". This is the DimensionIndex, Layer, and LocalIndex fields as a tuple or "coordinate". For example: (0, 0, 0) would be dimension 0, main layer, elevator zone.

## Checkpoints and Late Joins
Events which natively support checkpoints, late joins, and host migration are designated with the flag ``Network-synced``. Most events do not implicitly support this, however. Some events which are more susceptible to desync have a warning in their description. Sometimes this can be aleviated somewhat in EventsOnDoorOpen for the checkpoint door, but the unforunate reality is that fully supporting checkpoints and late joins is a massive endeavor. And checkpoints are buggy enough already in vanilla. Note that active, delayed AWO events will be terminated on checkpoint reload!

# WEE_EventData
Despite appearing similiar to vanilla events, AWO events have their own unique fields and properties. The code block below contains all general fields that are accepted in most AWO events.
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

**Type**\
The type of AWO event.
- Type: WEE_Type (enum)

**Condition**\
As vanilla, a boolean variable to determine if an event may execute. *Note that AWO checks Conditions AFTER Delay.*
- Type: Arrayable<WorldEventConditionPair>

**ConditionIndex**\
If -1, don't use any conditons for this event. Cannot be greater than 15.
- Type: int
- Default: -1

**IsTrue**\
This is the value the condition must be for the event to execute.
- Type: bool
- Default: false

**Trigger**\
*Use with caution!* Effects when an event will execute, such as in reactor startup or terminal command.
- Type: eWardenObjectiveEventTrigger (enum)
- Default: 0
- Accepted Values
  - None = 0
  - OnStart = 1
  - OnMid = 2
  - OnEnd = 3

**ChainPuzzle**\
Used in terminal commands and some events to spawn a chained puzzle. 
- Type: uint
- Default: 0

**UseStaticBioscanPoints**\
Related to ChainPuzzle for geomorphs which have scan aligns built in.
- Type: bool
- Default: false

**DimensionIndex**\
Part of the global index... the dimension.
Type: eDimensionIndex (enum)
Default: 0

**Layer**\
Part of the global index... the layer.
- Type: LG_LayerType (enum: byte)
- Default: 0

**LocalIndex**\
Part of the global index... the zone.
- Type: eLocalZoneIndex (enum)
- Default: 0

**Position**\
Used in some events... the global position. CConsole -> F2 is your friend.
- Type: Vector3
- Default: (0, 0, 0)

**WardenIntel**\
Display warden intel if not empty.
- Type: LocaleText

**SoundID**\
Play a (global) sound event.
- Type: uint
- Default: 0

**SoundSubtitle**\
Show subtitles if there is a sound event.
- Type: LocaleText

**DialogueID**\
Play a player dialogue event.
- Type: uint
- Default: 0

**Count**\
Used in some events as a value to apply.
- Type: int
- Default: 0

**Enabled**\
Used in some events as a boolean. Default is true, which is different from vanilla!
- Type: bool
- Default: true

**SpecialBool**\
Used in some events in conjunction with [ClearWardenIntelQueue](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#clearwardenintelqueue) to bypass disabled warden intel, when true. 
- Type: bool
- Default: false

**SpecialNumber**\
Used in some events as another value.
- Type: int
- Default: -1

**SpecialText**\
Used in some events as text.
- Type: LocaleText

**WorldEventObjectFilter**\
Proxies SpecialText. Can be used in some events which also use Position. The world event object must exist in the level and be enabled.
- Type: string

**SubObjective**\
Legacy code. Should add a custom subobjective if DoUpdate is true? But it's recommended to use the vanilla event equivalent or [MultiProgression](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#spawnnavmarker) instead.
- Type: WEE_SubObjectiveData

**CustomSubObjectiveHeader/CustomSubObjective**\
Same as vanilla, but type is LocaleText instead.
- Type: LocaleText

**Fog**\
Legacy code. Should change the fog if DoUpdate is true. But it's recommended to use the vanilla event equivalent instead.
- Type: WEE_UpdateFogData

</details>

# Misc
## Custom Success Screens
AWO adds support for custom success screens. This wiki won't go into detail on how to make them, but to use them simply add the prefab path to RundownDB's `SpecialOverrideData` -> `CustomSuccessScreen` for the level. Or use the [SetSuccessScreen](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#setsuccessscreen) event.

## Bug Fixes
- Fixes a vanilla bug where WardenObjectiveDB's `EventsOnGotoWinTrigger` set to 1 (WhenExitScanMakesProgress) did not reset on level cleanup.
- (AmorLib) Removes ability to tab-enter hidden commands.  