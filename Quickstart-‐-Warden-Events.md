This page serves as a guide and documentation for warden events and world events.

# Quickstart Guide
Before getting too deep into things, I suggest reading through the [modding wiki](https://gtfo-modding.gitbook.io/wiki/reference/datablocks) as a refresher for datablocks. 

## What is a warden event?
A warden event (henceforth "event") is an action that happens *during* gameplay, such as unlocking a door or turning off the lights mid-level. They are an essential component in creating unique levels!

There are six main ways to trigger events in the game: relating to security doors and the objective, custom terminal commands, world event triggers and world event chained puzzles, and via modded. As of R8, there are 33 warden events. 

## JSON Deserialization
Datablocks are groups of data which hold information in string fields. The process of converting JSON into code is called deserialization, and the reverse is serialization. In event definitions, the order of fields doesn’t matter, but keeping a consistent order is important for organization and good coding practices. Any unused fields for an event are simply ignored. For example, setting an EnemyID in a Type 9 event would have no effect.

## Event Pipeline
1. Event is activated\
  a. Event data is sent to `WardenObjectiveManager`\
  b. Event may be intercepted by [Inas's plugins](https://thunderstore.io/c/gtfo/p/Inas07/)\
  c. Event data is redirected to `WorldEventManager`\
  d. Event may be intercepted by AWO
2. Validate Type
3. Check Condition*
4. Wait for Delay
5. Display WardenIntel
6. Play dialogue event
7. Play sound event\
  a. Display SoundSubtitle, if there is a SoundID
8. Execute event
* AWO events check Condition AFTER Delay.

For terminal commands, [click here](https://gtfo-modding.gitbook.io/wiki/reference/nested-types/customterminalcommand#commandevents-list-wardenobjectiveeventdata-nested-type) for more info. Note that the Trigger field effects the order of events executing in terminal commands and reactor startups.

# WardenObjectiveEventData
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
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0,
  "Delay": 0.0,
  "Duration": 0.0,
  "ClearDimension": false,
  "WardenIntel": 0,
  "CustomSubObjectiveHeader": 0,
  "CustomSubObjective": 0,
  "SoundID": 0,
  "SoundSubtitle": 0,
  "DialogueID": 0,
  "FogSetting": 0,
  "FogTransitionDuration": 0.0,
  "EnemyWaveData": {
    "WaveSettings": 0,
    "WavePopulation": 0,
    "AreaDistance": 2,
    "WorldEventObjectFilterSpawnPoint": "",
    "SpawnDelay": 0.0,
    "TriggerAlarm": false,
    "IntelMessage": 0
  },
  "EnemyID": 0,
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "Count": 0,
  "Enabled": false,
  "TerminalCommand": 0,
  "TerminalCommandRule": 0,
  "AchievementKey": "",
  "SustainedEventSlotIndex": 0,
  "SustainedEventStateCount": 0,
  "SustainedEventStateDuration": 0.0,
  "SustainedEventDelay": 0.0,
  "WorldEventObjectFilter": ""
}
```

# List of Warden Events
## None
Does nothing special. Most commonly used as an event to display warden intel.
```json
{
  "Type": 0,
  "WardenIntel": ""
}
```

## OpenSecurityDoor
An event to open a security door at the specified global index.
```json
{
  "Type": 1,
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0
}
```

## UnlockSecurityDoor
An event to unlock a security door which has a `PuzzleType` of 3 (LockedWithNoKey).
```json
{
  "Type": 2,
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0
}
```

## AllLightsOff
An event that turns off all lights in dimension 0.
```json
{
  "Type": 3
}
```
There is a vanilla event override to turn off all lights in other dimensions.

## AllLightsOn
An events that turns back on all lights in dimension 0.
```json
{
  "Type": 4
}
```
There is a vanilla event override to turn on all lights in other dimensions.

## PlaySound
An event used to (only) play a sound event. If a WorldEventObjectFilter is specified and the sound event is non-global, the sound will actually play from that world event object.\
SoundSubtitles will only be displayed if there is a sound event due to bullshit.
```json
{
  "Type": 5,
  "SoundID": 0,
  "WorldEventObjectFilter": ""
}
```
There is a vanilla event override to play the sound event using the Position field instead.

## SetFogSetting
An event to change the fog setting. You can specify the dimension you want the fog to change for.
```json
{
  "Type": 6,
  "DimensionIndex": 0,
  "FogSetting": 0,
  "FogTransitionDuration": 0.0
}
```

## DimensionFlashTeam
An event to warp the lobby to a different dimension for the Duration, then warp them back. If ClearDimension is true, then the new dimension will be cleared of enemies (killed) upon warping back.
```json
{
  "Type": 7,
  "DimensionIndex": 0,
  "Duration": 0.0,
  "ClearDimension": true
}
```
It seems like there may be some special behavior if a WorldEventObjectFilter is specified...?

## DimensionWarpTeam
An event to warp the lobby to a new dimension. If ClearDimension is true, then the old dimension will be cleared of enemies (killed).
```json
{
  "Type": 8,
  "DimensionIndex": 0,
  "ClearDimension": true
}
```
It seems like there may be some special behavior if a WorldEventObjectFilter is specified...?

## SpawnEnemyWave
A very commonly-used event to spawn survival waves.\
If the SurvivalWaveSettingsDB's `m_survivalWaveSpawnType` is 0 (InRelationToClosestAlivePlayer), then the wave can use WorldEventObjectFilterSpawnPoint instead.
```json
{
  "Type": 9,
  "EnemyWaveData": {
    "WaveSettings": 0,
    "WavePopulation": 0,
    "AreaDistance": 2,
    "WorldEventObjectFilterSpawnPoint": "",
    "SpawnDelay": 0.0,
    "TriggerAlarm": false,
    "IntelMessage": 0
  }
}
```
[ExtraSurvivalWaveSettings](https://thunderstore.io/c/gtfo/p/Inas07/ExtraSurvivalWaveSettings/) adds more functionality to this event.

## StopEnemyWaves
An event which stops ALL active survival waves.
```json
{
  "Type": 10
}
```
[ExtraSurvivalWaveSettings](https://thunderstore.io/c/gtfo/p/Inas07/ExtraSurvivalWaveSettings/) adds more functionality to this event.

## UpdateCustomSubObjective
A simple event which lets you add a single custom subobjective to the hud. Due to bullshit, the event won't work with strings so you have to use TextDB ids.\
You can have both header and subheader, or only a header. To remove the custom subobjective set both fields to 0.
```json
{
  "Type": 11,
  "CustomSubObjectiveHeader": 0,
  "CustomSubObjective": 0
}
```

## ForceCompleteObjective
An event to force complete the objective for the layer. If there are any chained objectives it will move onto the next one if there are any.
```json
{
  "Type": 12,
  "Layer": 0
}
```

## LightsInZone
A weirdly complex event. I believe this event achieves something similiar to an active reactor startup affecting the light state (on/off), but in a specific zone? For example: the R8D2 megamom zone intro.
```json
{
  "Type": 13,
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0,
  "Duration": 0.0,
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "Count": 0,
  "Enabled": false
}
```
The global index is the zone to "toggle-animate" all lights in. If Count is greater than 0, then Duration is divided by Count and used as a "SectionDelay". The value of Count is also used as a "SectionCount". (No, I don't really know how to explain what these do.) The Position is the direction the lights should change from. Enabled sets the lights on or off.

## LightsInZoneToggle
Identical to Type 13, except it ignores Enabled and "toggle-animates" the inverse of the current zone light state (on/off).
```json
{
  "Type": 14,
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0,
  "Duration": 0.0,
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "Count": 0
}
```
You could alternatively use this event or the former to individually toggle all lights on/off in a single zone instantaneously, rather than the whole dimension like in Type 3 or 4.

## AnimationTrigger
An event to trigger a world event animation. It's heavily tied to what you can setup in Unity.
```json
{
  "Type": 15,
  "Enabled": false,
  "WorldEventObjectFilter": ""
}
```

## SpawnEnemyOnPoint
An event to spawn a single enemy on a world event object. The enemy is hibernating if Enabled is false and agressive otherwise. It seems like spawning enemies as scouts mostly doesn't work.
```json
{
  "Type": 16,
  "EnemyID": 0,
  "Enabled": false,
  "WorldEventObjectFilter": ""
}
```
There is a vanilla event override to spawn the enemy using the Position field instead. And also to spawn more than one enemy using Count.

## SetNavMarker
An event used in R8 to activate a nav marker to guide players. Only works for world event nav markers built into the geomorph. Enabled toggles the visibility of the nav marker.
```json
{
  "Type": 17,
  "Enabled": false,
  "WorldEventObjectFilter": ""
}
```

## StepProgressionObjective
Unused or seemingly broken?
```
- missing
```
Internally, it seems like the event does something host-only to a zone-related progression objective with Count?

## SetWorldEventCondition
A very useful event to set a boolean variable to block or allow other warden events executing. A ConditionIndex of -1 is ignored, and otherwise can *only* be the values of 0-15.
```json
{
  "Type": 19,
  "Condition": {
    "ConditionIndex": -1,
    "IsTrue": false
  }
}
```
*Note that in vanilla the condition is checked BEFORE a Delay, but for AWO events the condition is checked AFTER a Delay.*

## LockSecurityDoor
An event that locks security doors. These doors' interaction text will become an empty string. 
```json
{
  "Type": 20,
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0
}
```
The door may only be lockable if it is "Unlocked"?

## SetTerminalCommand
An event which hides/unhides terminal commands on specific terminals (world event terminals).
```json
{
  "Type": 21,
  "Enabled": false,
  "TerminalCommand": 0,
  "TerminalCommandRule": 0,
  "WorldEventObjectFilter": ""
}
```
While convenient, [AddTerminalCommand](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#addterminalcommand), [HideTerminalCommand](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#hideterminalcommand), and [UnhideTerminalCommand](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#hideterminalcommand) are competent alternatives which work on *any* terminals.

## ActivateChainedPuzzle
An event which activates a world event chained puzzle. It does not spawn any chained puzzles on its own!
```json
{
  "Type": 22,
  "WorldEventObjectFilter": ""
}
```

## LightOnWorldEventObject
Unused or seemingly broken?
```
- missing
```
Purely speculating... I think this event may change the light state of nearby lights in an area to a world event object with Enabled?

## AddToTimer
An event used in R8E2 for the survival timer. A positive Duration increases the time remaining and vice versa.\
I don't know if this event works for more than just the WardenObjectiveDB's `Survival_TimerToActivateTitle`?
```json
{
  "Type": 24,
  "Duration": 0.0
}
```
[AdjustAWOTimer](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#adjustawotimer) is a competent alternative in conjunction with [Countdown](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#countdown).

## ResetTimer
Unused or seemingly broken?
```
- missing
```

## WinOnDeath
An event used in R8E1 and R8A2 secondary to grant a victory upon all players going down.
```json
{
  "Type": 26
}
```

## ForceInstantWin
An event used in R8C2 and R8E2 to force complete the level. 
```json
{
  "Type": 27
}
```
There may be some issues with this event if the other objectives are not completed? See [ForceCompleteLevel](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#forcecompletelevel) for an alternative.

## DialogueOnClosest
Am event used extensively in R8 to trigger a dialogue event based on the player closest to a world event object.
```json
{
  "Type": 28,
  "DialogueID": 0,
  "WorldEventObjectFilter": ""
}
```
While useful, it does not support specific characters. See [ForcePlayPlayerDialogue](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#forceplayplayerdialogue) for an alternative.

## GetAchievement
An event used in vanilla to grant Steam achievements to the players. There's not much point of using this event in modded. 
```json
{
  "Type": 29,
  "AchievementKey": ""
}
```
The AchievementKey is a string id, and there seem to be internal validation checks for the level and rundown.

## ClearDimension
An event to kill all enemies brutally in a dimension.
```json
{
  "Type": 30,
  "DimensionIndex": 0
}
```

## StartRepeatingFog
An event used in R8C1 for the repeating fog. There's a lot of bullshit going on and it can only be used for fog to my knowledge.\
Internally all of the general event fields, such as SoundID, are cached and repeated as well.
```json
{
  "Type": 31,
  "DimensionIndex": 0,
  "FogSetting": 0,
  "FogTransitionDuration": 0.0,
  "SustainedEventSlotIndex": 0,
  "SustainedEventStateCount": 0,
  "SustainedEventStateDuration": 0.0,
  "SustainedEventDelay": 0.0
}
```
Strongly recommend using [StartEventLoop](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#starteventloop), instead.

## StopSustainedEvent
Unused or seemingly broken? It should be able to stop active sustained events?
```json
{
  "Type": 32,
  "SustainedEventSlotIndex": 0
}
```
Strongly recommend using [StopEventLoop](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#starteventloop), instead.

## EventBreak
An event used only in WardenObjectiveDB's `EventsOnActivate` for certain objectives.
```json
{
  "Type": 999
}
```
Type 999 is used to "hault" executing further events until the next objective progress is reached. You should have a Type 999 for each objective item, -1 (since the last EventBreak doesn't really matter). For example, for a 3x gather items objective, the structure is like this:
- Events on 1st pickup
- EventBreak
- Events on 2nd pickup
- EventBreak
- Events on 3rd pickup

# World Events
There's a lot of mysticism and uncertainty surrounding world events, but they are actually very useful!

## What is a world event?
The name is incredibly misleading. World events (WE) are *not* their own set of warden events. Rather, a world event is a uniquely-named Unity GameObject with specific Components, built into a geomorph or item, which act as a spawn point, trigger, or animation.

### WE Objects
Enemy spawnpoint, SpecificTerminal, SpecificPickup, WorldEventChainedPuzzle, WE Nav Markers

### WE Triggers
Collision, LookAt, Interact
These can even be on items, as seen in the R7D2 datastick.

### EventsOnTrigger
You'll notice events here have an extra field: WorldEventTriggerObjectFilter - string. These events are also a different type from WardenObjectiveEventData: WorldEventFromSourceData. When a WE trigger activates, it executes all events in *any* zone's EventsOnTrigger with a matching WorldEventTriggerObjectFilter.

### WE Animations
This wiki won't go too in depth into setting up animations in Unity. There are a few commonly used animations that may be worth mentioning? Enabling or disabling a GameObject, activating animation sequences via events...