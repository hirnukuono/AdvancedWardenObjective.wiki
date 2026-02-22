This page serves as a guide and documentation for warden events and world events.

# Quickstart Guide
Before getting too deep into things, I suggest reading through the [modding wiki](https://gtfo-modding.gitbook.io/wiki/reference/datablocks) as a refresher for datablocks. 

I also strongly recommend changing the language mode of VSCode to "JSON With Comments" so that it doesn't complain about comments, and utilizing "Format Document" (Alt+Shift+F, or via right click context menu) when copy-pasting!

![lang mode](https://github.com/user-attachments/assets/97bf4f9b-0b09-4a3c-929d-d437052b49ac)\
<img width="879" height="619" alt="image" src="https://github.com/user-attachments/assets/6bbae05c-9d23-4eab-8903-6f88a72e0959" />
![format doc](https://github.com/user-attachments/assets/91cf8b9b-df25-420f-bc0e-9b460032a4d5)

## What is a warden event?
A warden event (henceforth "event") is an action that happens *during* gameplay, such as unlocking a door or turning off the lights mid-level. They are an essential component in creating unique levels!

There are six main ways to trigger events in the game: relating to security doors and the objective, custom terminal commands, world event triggers and world event chained puzzles, and via modded means. As of R8, there are 33 vanilla warden events. 

## JSON Deserialization
Datablocks are groups of data which hold information in string fields. The process of converting JSON into code is called deserialization, and the reverse is serialization. In event definitions, the order of fields doesn’t matter, but keeping a consistent order is important for organization and good coding practices. Any unused fields for an event are simply ignored and left at their default values. For example, setting an EnemyID in a Type 9 event would have no effect. It may improve readability to only include the fields that you are using for that event.   

## Event Pipeline
1. Event is activated\
  a. Event data is sent to `WardenObjectiveManager`\
  b. Event may be intercepted by [Inas's](https://thunderstore.io/c/gtfo/p/Inas07/) or other plugins\
  c. Event data is redirected to `WorldEventManager`\
  d. Event may be intercepted by AWO
2. Validate Type
3. Check Condition*
4. Wait for Delay\
  a. If AWO event, terminate active delayed event on checkpoint reload
5. Display WardenIntel
6. Play dialogue event
7. Play sound event\
  a. Display SoundSubtitle, if there is a SoundID
8. Execute event
* NOTE: AWO events check Condition AFTER Delay. Vanilla events check Condition BEFORE Delay.

For terminal commands, [click here](https://gtfo-modding.gitbook.io/wiki/reference/nested-types/customterminalcommand#commandevents-list-wardenobjectiveeventdata-nested-type) for more info. Note that the Trigger field effects the order of events executing in terminal commands and reactor startups. Most events do not support checkpoints, late joins, or host migration.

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
An event used to (only) play a sound event. If a WorldEventObjectFilter is specified and the sound event is non-global, the sound will actually play from that world event object. There may be odd behavior with looping sounds if played in this way.\
SoundSubtitles will only be displayed if there is a sound event due to bullshit.
```json
{
  "Type": 5,
  "SoundID": 0,
  "WorldEventObjectFilter": ""
}
```
There is a vanilla event override to play the sound event using the Position field instead. There is an AWO event to display subtitles without needing a sound event.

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
A weirdly complex event. I believe this event achieves something similiar to an active reactor startup affecting the lights state, but in a specific zone and only on/off? For example: the R8D2 megamom zone intro.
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
An event to spawn a single enemy on a world event object. The enemy is hibernating if Enabled is false and agressive otherwise. It seems like spawning enemies as scouts mostly doesn't work?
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
The door may only be lockable if it is "Unlocked" or depending on the door state?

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
While useful, it does not support specific characters for different intensity states. See [ForcePlayPlayerDialogue](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#forceplayplayerdialogue) for an alternative.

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
World events (WE) are *not* their own set of warden events. Rather, a world event is a uniquely-named Unity GameObject with specific components, built into a geomorph or item, which act as a spawn point, trigger, or animation. This has the unfortunate side effect of primarily only being customizable in Unity. You can use my mod,  AdditionalRundownAdvancements ([ARA](thunderstore.io/c/gtfo/p/Amorously/AdditionalRundownAdvancements/)), to create your own WE objects via datablocks and add extra functionality to them.

World events can be broken down into three types: objects, triggers, and animations. I suggest reading through [Mr. Bro's documentation](https://docs.google.com/document/d/10aE3jB7t0PQjoAWCT96Mkj7YAjijiP6bmzWzFdbuqms/edit?tab=t.0#heading=h.p0z5b4f32h8p) on world events, as it goes slightly more in-depth. Huge thanks to [Doggy](https://thunderstore.io/c/gtfo/p/TheDoggyDoge/) for helping write this part!

## WE Objects
### `LG_WorldEventObject`
The basic component or "script" required on *all* WE objects. Can be used to specify enemy spawns, sound event locations, specific terminals, AWO events, and more. The best way to know what WE objects are available is to either look at the tile in [CConsole](https://thunderstore.io/c/gtfo/p/GTFOModding/CConsole/), Unity, [UnityExplorer](https://thunderstore.io/c/gtfo/p/GTFOModding/UnityExplorer_IL2CPP/), or in datablocks. World event objects are identified by their WorldEventObjectFilter in events. They can share the same name, and if so, one WE object will be randomly selected among them.

Fun fact, every security door has a unique world event object. It is formatted similiarly to [TSL](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Terminal-Serial-Lookup-(TSL)): ``WE_DoorSpeaker_0_0_0``. The first number is the dimension index, second is layer, third is local index. Note that sometimes, depending on the plug, the door speaker may be inside/above/under a wall or floor.

### SpecificTerminals
A nested type in LevelLayoutDB for spawning WE terminals off of a world event object. Note that terminals spawned by this method will always be the standard terminal prefab (not the mini-terminal or cyberdeck) unless overriden in ARA. WE Terminals can be referenced in a timed terminal sequence (TTS) objective or [Type 21](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Quickstart-%E2%80%90-Warden-Events#setterminalcommand) event. Useful for particular terminal spots without having to go through [ExtraObjectiveSetup](https://thunderstore.io/c/gtfo/p/Inas07/ExtraObjectiveSetup/). Note however that they can spawn inside of markers if you're not careful. 
```json
"SpecificTerminalSpawnDatas": [
  {
    "WorldEventObjectFilter": "WE_Terminal_01",
    "IsWardenObjective": false,
    "WardenObjectiveChainIndex": 0,
    "LocalLogFiles": [],
    "UniqueCommands": [],
    "StartingStateData": {}
  }
]
```

### SpecificPickups
A nested typed in LevelLayoutDB for spawning big pickup items off of a world event object, rather than via marker, as long as the WE object is on, above, or below valid nav mesh. In vanilla the only use of this is in R7D1 under the floor (...ignore the animation fuckery going on).
```json
"SpecificPickupSpawningDatas": [
  {
    "PickupToSpawn": 0,
    "WorldEventObjectFilter": "WE_Pickup_01"
  }
]
```

### WorldEventChainedPuzzles
Another nested type in LevelLayoutDB for special chained puzzles which execute warden events upon completing. This requires another component on the WE object: `LG_WorldEventChainPuzzle`. WorldEventChainedPuzzles (WECP) will start at the location of the WE object, and are activated by a [Type 22](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Quickstart-%E2%80%90-Warden-Events#activatechainedpuzzle) event.\
They can even be moved with animations, which will move the scan aswell! (Though, it can be buggy with T scans.) Disabling the object disables the scan, but also bricks the scan when its re-enabled.
 ```json
 "WorldEventChainedPuzzleDatas": [
  {
    "ChainedPuzzle": 0,
    "WorldEventObjectFilter": "WECP_01",
    "EventsOnScanDone": []
  },
 ]
```
 
### World Event Nav Markers
This does not deserve much explanation as it is heavily redundant with AWO [SpawnNavMarker](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#spawnnavmarker). In vanilla, it is used extensively in R8. There are two additional components required: `PlaceNavMarkerOnGO` and `LG_WorldEventNavMarker`. See the [Type 17](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Quickstart-%E2%80%90-Warden-Events#setnavmarker) event for how to use.

![WE Nav Marker](https://github.com/user-attachments/assets/2652ffe1-60f5-4e77-8bed-0f274cbdd4af)

## WE Triggers
A world event trigger is WE object which activates under specific actions of the players, such as via collision or line-of-sight. Each WE Trigger has specific components that change how they react.

### EventsOnTrigger
The primary purpose of WE triggers is to execute warden events! Each zone has a list field called EventsOnTrigger, and events in this list are a different type (`WorldEventFromSourceData`) with an additional string field called WorldEventTriggerObjectFilter. When a WE trigger activates, it executes *all* events with a matching WorldEventTriggerObjectFilter, even matching events in other zones if there are any.

AWO events are compatible in EventsOnTrigger, and I strongly recommended nesting multiple events events under each WorldEventTriggerObjectFilter for better organization!
```json
"EventsOnTrigger": [
  {
    "WorldEventTriggerObjectFilter": "Evt_Triggerbox_01",
    "Type": 20000,  
    "NestedEvent": {
      "Type": "ActivateAll",
      "EventsToActivate": []
    }
  }
]
```

### Collision Triggers
A WE trigger activated by a player moving into its collider. Uses the component `LG_CollisionWorldEventTrigger`. Has an "Is Toggle" option, which allows it to be activated multiple times (usually undesired).

![Collision Trigger](https://github.com/user-attachments/assets/691ce686-8ff5-4a5d-b8f5-1c99b9a6beb1)

### LookAt Triggers
A WE trigger activated by a player having line-of-sight within a specific distance. Uses the component `LG_LookAtWorldEventTrigger`. Has a "Lookat Max Distance" option, which allows the distance to be set; and an "Is Toggle" option, which allows the trigger to be activated multiple times (usually undesired).

![LookAt Trigger](https://github.com/user-attachments/assets/d8b51818-12f7-467d-a71a-e5777c6714ab)

### Interact Triggers
A somewhat more complex WE trigger activated by a player completing its interaction prompt on the hud. Uses the component `LG_InteractWorldEventTrigger`. The interaction prompt can be setup to require a type of big pickup, and the trigger will "eat" the item similiar to a generator and power cell. This can even be placed on items as seen in the R7D1 datastick. The component has the following fields:

![Interact Trigger](https://github.com/user-attachments/assets/f9663ae5-2f26-4d35-98d8-750e973c73ce)

**Collider To Own**
Collider used for interaction.

**Interaction Text**
TextDB ID used for the interaction text.

**Is Toggle**
To allow multiple interaction triggers.

**Insert Type**
BigPickup types that are required for insert: None, Power Cell, Small HSU, and Crate. Note that some big pickups have the same types as others, like MWP and Neonates are both Small HSU.

**Carry Align**
Transform position that the big pickup item is set to when inserting. For example being aligned inside the generator cell slot.

**Remove Item On Insert**
Removes big pickup item when interacted with if enabled.

**Item State After Insert**
Defines the state of the big pickup after interaction.
- `Default`: Allows the item to be picked up again after interacting.
- `Inserted_Visible_Not Interactable`: Inserts the item, the item is visible on the CarryAlign but cannot be picked up.
- `Inserted_Disabled`: Inserts the item, and disabled the item completely, so its not visible in the CarryAlign.

## WE Animations
This wiki won't go too in depth into setting up animations in Unity. Most commonly, WE animations are initially activated by a [Type 15](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Quickstart-%E2%80%90-Warden-Events#animationtrigger) event. These could be used to enable/disable a GameObject or play an actual animation. For example: the security sensors in R8D1 and R8A2.

There are two key components for working with world event animations: an animation trigger and animation sequencer.

### Animation Trigger
An animation trigger starts an animation sequencer, which controls the order of animations and sounds played. Requires the standard WE object component! It has the component `LG_WorldEventAnimationTrigger` with the following fields:

![WE Animation Trigger](https://github.com/user-attachments/assets/5c7d04ad-183d-4c73-b24f-3aae479d2c8c)

**Play Reset On Startup**
This defines if events listed in the script are activated upon generation of the level. If enabled, it will activate all the "GameObjects/Animations On Reset" when the level is dropped into. 

**Game Objects To Activate On Trigger**
This controls if a GameObject is enabled or disabled when a Type 15 event is executed with Enabled true.

**Game Objects to Activate On Reset**
The is the inverse of "On Trigger", where it is activated when a Type 15 event is executed with Enabled false, or if "Play Reset On Startup" is active. The Enabled field must alternative between true and then false for the "On Reset" to activate.

**Animations On Trigger**
This is the same as "On Trigger", but it starts an animation sequencer instead.

**Animations On Reset**
This is the same as "On Reset", but it starts an animation sequencer instead.

### Animation Sequencer
An animation sequencer controls the order of animations, SFX, and GameObjects and is started by an animation trigger. It has the component `LG_AnimationSequencer` with the following fields:

![animation sequencer](https://github.com/user-attachments/assets/35990d00-aad6-45f1-81f4-a6108a8a5121)

**Debug Name**
Not an important field. Simply used for organizational purposes.

**Animator**
This ties in with the animation controller it will be activating animations on. Use the same GameObject with the animation controller you are using.

**Size**
How many sequences you want to run, for running multiple animations, sfx, etc.

**Trigger Time**
Delay until the sequence fires after the event is run. So you could run the first sequence after 5 seconds with Trigger Time 5, then second sequence after 10 seconds, etc.

**Animation**
What animation you want to run on the animation controller. Just input the name of the animation listed in the animation controller.

**Animation Sequence**
Trigger another animation sequencer. Useful if you are working with multiple animation controllers.

**Sound Event**
Triggers a sound on the position of the animation sequencer GameObject.\
Note that you need to use the name of the sound event, and not the id!

**Activation GO**
Same premise as the animation trigger, you can disable or enable a game object, this is the game object in question.

**Activation Mode**
Enable or disable the GameObject.

**Soundkill After Seconds**
Kills sounds from the "Sound Event" field after the duration. If 0, then the sound event won't be killed.

