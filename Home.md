# Advanced Warden Objective
__Flowaria__\
__Hirnukuno__\
__Amorously__

## Notable Default Deserialized Fields
These are the fields that will be deserialized from JSON and interpreted by AWO.

<details>
  <summary>(Expand)</summary>
<br>

Unless you hate yourself, please don't actually copy paste this block for your AWO events lol.
```json
{
  "Type": 0,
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
  },
  "CleanUpEnemiesBehind": true,
  "Reactor": {},
  "Countdown": {},
  "SetZoneLight": {},
  "CleanupEnemies": {},
  "SpawnHibernates": {},
  "SpawnScouts": {},
  "AddTerminalCommand": {},
  "HideTerminalCommand": {},
  "UnhideTerminalCommand": {},
  "NestedEvent": {},
  "StartEventLoop": {},
  "EventLoop": {},
  "TeleportPlayer": {},
  "InfectPlayer": {},
  "DamagePlayer": {},
  "RevivePlayer": {},
  "AdjustTimer": {},
  "Countup": {},
  "NavMarker": {},
  "CameraShake": {},
  "Portal": {},
  "SuccessScreen": {},
  "MultiProgression": [],
  "WaveRoarSound": {},
  "CustomHudText": {},
  "SpecialHudTimer": {},
  "PlayerDialogue": {},
  "SetTerminalLog": {},
  "ObjectiveItems": []
}
```
</details>

  - By default (even in vanilla warden events), `SoundSubtitle` will only play if there is also a `SoundID`. Use the `PlaySubtitles` event otherwise.
  - <u>`Enabled` is default true, which is different from vanilla warden events!</u>
  - `SpecialBool` is currently unused.
  - `WorldEventObjectFilter` proxies `SpecialText`.
  - `EventLoop` proxies `StartEventLoop`.
  - `SubObjective` and `Fog` <i>should(?)</i> work on any AWO event if `DoUpdate` is true, but using the vanilla warden event equivalents instead is recommended.

### LocaleText
Any field marked with `LocaleText` accepts both a TextDB id and a string. This includes: `WardenIntel`, `SoundSubtitle`, and `SpecialText`.

### Field Fallbacks
For events with duplicate nested and non-nested fields (a common one being `Duration`), a "fallback" has been implemented to determine which field to use. To support backwards compatiblilty with older AWO event datablocks, the nested field will be selected first if it is not its default value. Otherwise, the non-nested field will be used. For some events, a warning will be outputted in the console if both fields are their default values. 
\
Example: in `Countdown`, the nested `Duration` field is 10 but the non-nested `Duration` is 0. In this scenario, the duration used for the event will be 10.

## Custom Success Screens
AWO also adds support for custom success screens. This wiki won't go into how to make them, but to use them simply add the prefab path to `RundownDB` -> `SpecialOverrideData` -> `CustomSuccessScreen` for the level. Or use the `SetSuccessScreen` event.
