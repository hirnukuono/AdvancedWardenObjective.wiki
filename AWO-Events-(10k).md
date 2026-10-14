# OG Events
## CloseSecurityDoor
An event to close security doors. Works best with normal security doors.
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 10000, // CloseSecurityDoor
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "CleanUpEnemiesBehind": true
}
```
Note that opening the door again will trigger any "EventsOnOpen". 

**CleanUpEnemiesBehind**\
Recursively despawns enemies on the opposite side of the door from the host.
- Type: bool
- Default: true

## LockSecurityDoor
A variation of the vanilla event which locks security doors and allows you to change the interaction text. 
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 10001, // LockSecurityDoor
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "SpecialText": 0 
}
```
If you are executing this event on the same door that triggered it, make sure to add a delay of any length. Failure to do so can cause the door state to be set incorrectly, causing several other issues. (Note: the event may still fail regardless of delay in some circumstances.)

<details>
  <summary><b>More info (expand)</b></summary>
If you run a door-related AWO event on any state-change event (e.g. EventsOnApproach, EventsOnDoorScanDone), it will set the state that it was going to originally as last status instead of the locked state. This can cause bugs like being unable to use an Unlock event to unlock the door, because its LastStatus is Unlocked despite its State being Locked (and the WorldEventManager won't Unlock a door with LastStatus set to Unlocked).
</details>
<br>

**SpecialText**\
Add custom text to the locked door. The color of the normal door text is `#B2A151`.
- Type: LocaleText

## SetDoorInteraction
An event to change the interaction text for a security door.
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 10002, // SetDoorInteraction
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "SpecialText": 0 
}
```
I advise against executing this event on the same door that triggered it (e.g. EventsOnApproach), it will most likely fail and do nothing.

**SpecialText**\
Add custom text to the door, without having to lock it. The color of the normal door text is `#B2A151`.
- Type: LocaleText

## TriggerSecurityDoorAlarm
An event to activate a security door's chained puzzle.
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 10003, // TriggerSecurityDoorAlarm
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0
}
```
If you are executing this event on the same door that triggered it, make sure to add a delay of any length. Failure to do so can cause the door state to be set incorrectly, causing several other issues. (Note: the event may still fail regardless of delay in some circumstances.)

<details>
  <summary><b>More info (expand)</b></summary>
If you run a door-related AWO event on any state-change event (e.g. EventsOnApproach, EventsOnDoorScanDone), it will set the state that it was going to originally as last status instead of the locked state. This can cause bugs like being unable to use an Unlock event to unlock the door, because its LastStatus is Unlocked despite its State being Locked (and the WorldEventManager won't Unlock a door with LastStatus set to Unlocked).
</details>
<br>

## SolveSecurityDoorAlarm
Changes a security door's state from "LockedWithChainedPuzzle" to "Unlocked". Does not clear active scans or execute events on EventsOnDoorScanStart/Done. 
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 10004, // SolveSecurityDoorAlarm
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0
}
```
See [ForceCompleteChainPuzzle](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#forcecompletechainpuzzle) to complete active scans!

## StartReactor
An event to initiate a reactor startup/shutdown.
```jsonc
{
  "Type": 10005, // StartReactor
  "Layer": 0
}
```

## ModifyReactorWaveState
An event to jump to a different stage of a reactor startup.
```jsonc
{
  "Type": 10006, // ModifyReactorWaveState
  "Layer": 0,
  "Reactor": {
    "State": "Intro", // Accepted enums: Intro, Wave, Verify, Idle
    "Wave": 1,        
    "Progress": 0.0   
  }
}
```

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**State**\
New reactor state to change to.
- Type: WaveState (enum)
- Default: "Intro"
- Accepted Values:
  - Intro
  - Wave
  - Verify
  - Idle

**Wave**\
New wave index, starts from 1.
- Type: int
- Default: 1

**Progress**\
New wave progress, from 0.0 ~ 1.0.
- Type: float
- Default: 0.0

</details>

## ForceCompleteReactor
Force complete a reactor startup/shutdown.
```jsonc
{
  "Type": 10007,  // ForceCompleteReactor
  "Layer": 0
}
```

## ForceCompleteLevel
Force complete a level (main objective only).
```jsonc
{
  "Type": 10008 // ForceCompleteLevel
}
```

## ForceFailLevel
Force fail a level.
```jsonc
{
  "Type": 10009 // ForceFailLevel
}
```

## Countdown
Start a countdown on the hud similiar to the vanilla survival timer.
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
"EventsOnProgress": [
  {
    "Progress": 0.0,  // clamped range from 0.0 - 1.0
    "Events": []      
  }
]
```
Note if using this event in "EventsOnElevatorLand", add a small delay.\
Starting a new [Countdown](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#countdown), [Countup](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#countup), or [CustomHudText](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#customhudtext) will terminate the previous one and will not execute anymore of its events. Restoring from a checkpoint or host migration will terminate Countdown. Late-join players, as of the current version, won't be able to see the countdown or execute clientside events.

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Duration**\
Can be greater than 60 minutes, unlike vanilla survival timer. Can also be 0.0.
- Fallback: General field (preferred). `Countdown`-nested (priority). 
- Type: float

**CanShowHours**\
Show the time in H:MM:SS if Duration > 60 minutes.
- Type: bool
- Default: true

**TitleText**\
Custom text for the title/header. Can be empty.
- Alt. Name: TimerText
- Type: LocaleText

**TimerColor**\
Accepts most HTML colors or hex values.
- Type: Color
- Default: "red"

**EventsOnProgress**\
Execute events based on the progress of the original Duration. Events will only execute once.
- Type: List[EventsOnTimerProgress]

<details>
  <summary>EventsOnTimerProgress</summary>
<br>

**Progress**\
Clamped range from 0.0 to 1.0.
- Type: float

**Events**\
Events to execute at this point. Only executes once!
- Type: List[WardenObjectiveEventData]

</details>
<br>

**EventsOnDone**\
Events executed on timer completing.
- Type: List[WardenObjectiveEventData]

</details>

## SetLevelFailCheckEnabled
If Enabled is false, the level will not end even if all players are downed.
```jsonc
{
  "Type": 10011, // SetLevelFailCheckEnabled
  "Enabled": true
}
```

## SetLevelFailWhenAnyPlayerDowned
If Enabled is true, insta-fail the level when any player goes down.
```jsonc
{
  "Type": 10012, // SetLevelFailWhenAnyPlayerDowned
  "Enabled": true
}
```

## KillAllPlayers
Kill all players.
```jsonc
{
  "Type": 10013 // KillAllPlayers
}
```

## KillPlayersInZone
Kill all players in the specified zone.
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 10014, // KillPlayersInZone
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0
}
```

## SolveSingleObjectiveItem
```
  - obsolete
```

## SetLightDataInZone
An event to change the light settings of a zone mid-level.
- AllowArrayableGlobalIndex
- Network-synced
```jsonc
{
  "Type": 10016, // SetLightDataInZone
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "SetZoneLight": {
    "Type": "SetZoneLightData", // Accepted enums: RevertToOriginal, SetZoneLightData, TransitionToOriginal
    "LightDataID": 69,
    "TransitionDuration": 1.0,
    "Seed": 0
  }
}
```

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Type**\
Change lights mode.
- Type: ModifierType (enum: byte)
- Default: "RevertToOriginal"
- Accepted Values:
  - RevertToOriginal: Instantly reverts zone lights back to their original settings.
  - SetZoneLightData: Lerp into the new light settings over the transition duration.
  - TransitionToOriginal: Lerp into the original light settings over the transition duration.

**LightDataID**\
LightSettingsDataBlock ID to change zone lights to.
- Type: uint
- Default: 0

**TransitionDuration**\
Time to transition to new light settings.
- Type: float
- Default: 0.5

**Seed**\
If Seed is 0, then it rolls a random number each time the event executes.
- Type: int
- Default: 0

</details>

## AlertEnemiesInZone
An event to alert any sleeping enemies in a zone.
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 10017, // AlertEnemiesInZone
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "SpecialNumber": -1
}
```
**SpecialNumber**\
If -1, use all areas in zone. Otherwise use specific area (starts at 0).
- Type: int
- Default: -1

## CleanupEnemiesInZone
An event to either kill or despawn enemies in a zone.
- AllowArrayableGlobalIndex
- [WEE_CleanupEnemiesData]
```jsonc
{
  "Type": 10018, // CleanupEnemiesInZone
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "CleanupEnemies": {
    "Type": "Despawn", // Accepted enums: Despawn, Kill
    "AreaIndex": -1,
    "AreaBlacklist": [],
    "IncludeHibernate": true,
    "IncludeAggressive": true,
    "IncludeScout": true,
    "ExcludeEnemyID": [],
    "IncludeOnlyID": []
  }
}
```
<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Type**\
Change cleanup mode.
- Type: CleanUpType (enum)
- Default: "Despawn"
- Accepted Values:
  - Despawn
  - Kill
  
**AreaIndex**\
If -1, use all areas in zone. Otherwise use specific area (starts at 0).
- Type: int
- Default: -1

**AreaBlacklist**\
An array of areas to ignore when AreaIndex is -1. Example: the elevator room in Zone_0.
- Type: int[]

**IncludeHibernate**\
Include sleeping enemies in cleanup.
- Type: bool
- Default: true

**IncludeHibernate**\
Include aggressive enemies in cleanup.
- Type: bool
- Default: true

**IncludeScout**\
Include scouts in cleanup.
- Type: bool
- Default: true

**ExcludeEnemyID**\
Exclude these enemy IDs in cleanup (blacklist).
- Type: uint[]

**IncludeOnlyID**\
Only cleanup these enemy IDs (whitelist).
- Type: uint[]

</details>

## SpawnHibernateInZone
An event to spawn hibernating enemies in a zone.
- AllowArrayableGlobalIndex
- [WEE_SpawnHibernateData]
```jsonc
{
  "Type": 10019, // SpawnHibernateInZone
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Count": 1,
  "Enabled": true,
  "SpawnHibernates": {
    "AreaIndex": -1,
    "AreaBlacklist": [], 
    "EnemyID": 0,    
    "PlacementRandomWeight": 0.25,
    "PlacementScore": 3.0,
    "ResetPlacementInfo": false,
    "Position": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Rotation": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "RandomizeRotation": false
  },
  "WorldEventObjectFilter": ""
}
```
Now uses the same placement logic as vanilla. This gives a few benefits:
- Enemies will spawn away from walls and objects far more consistently.
- Enemies spawning on boxes is much rarer if not impossible.
- Spawn locations will not conflict with vanilla spawns (until space runs out).

<details>
  <summary><b>Fields (expand)</b></summary>

Note: Will attempt to spawn enemies at least 3.5 meters away from players in the same area. Only 100 spawn locations are stored per-area in a circular array. If more than 100 hibernates spawn in an area, it will cycle back to the beginning and spawn enemies on top of each other. 

**Enabled**\
If Enabled is true after ten failed attempts spawning a hibernate, cope and spawn the enemy anyways.
- Type: bool
- Default: true

**AreaIndex**\
If -1, use all areas in zone. Otherwise use specific area (starts at 0). 
- Type: int
- Default: -1

**AreaBlacklist**\
An array of areas to ignore when AreaIndex is -1. Example: the elevator room in Zone_0.
- Type: int[]

**EnemyID**\
Enemy ID to spawn. Unless someone asks for it, there is neither a general field nor fallback for this.
- Type: uint
- Default: 0

**Count**\
Number of hibernates to spawn.
- Fallback: `SpawnHibernates`-nested (priority). General field (preferred).
- Type: int

**PlacementRandomWeight**\
Determines how much randomness contributes to the "available room" an area has when finding a spawn area. At 0, it prioritizes the most "empty" area. At 1, it picks among areas with equal chance.
- Type: float
- Default: 0.25

**PlacementScore**\
Determines how much "room" each enemy spawn takes up in the area they're placed in.
- Type: float
- Default: 3.0

**ResetPlacementInfo**\
Resets the internal position cycle back to the start. Can be used if you are replacing previous spawns and duplicates with them don't matter, such as when the players have not reached the target area(s).
- Type: bool
- Default: false

**Position**\
Can be used when Count = 1, otherwise it's random. Must be on valid nav mesh.
- Fallback: `SpawnHibernates`-nested (preferred, priority). General field (accepted).
- Type: Vector3

**Rotation**\
Used when Count = 1. If Count > 1, then this field is ignored and the enemy rotation is random.
- Type: Vector3
- Default: (0, 0, 0)

**RandomizeRotation**\
If Count = 1 and this field is true, then the Rotation field above is ignored and the enemy rotation is random.
- Type: bool
- Default: false

**WorldEventObjectFilter**
- Alt. Name: SpecialText
- Position Fallback: Position
  - If Position is zero and WorldEventObjectFilter is not empty, exists, and is enabled, then use the position of the world event object instead.
- Type: string

</details>

## SpawnScoutInZone
An event to spawn scouts in a zone.
- AllowArrayableGlobalIndex
- Arrayable[WEE_SpawnScoutData]
```jsonc
{
  "Type": 10020, // SpawnScoutInZone
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Count": 1,
  "SpawnScouts": {
    "AreaIndex": -1,
    "AreaBlacklist": [],
    "GroupType": 3,
    "Difficulty": 0    
  },
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "WorldEventObjectFilter": ""
}
```

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

Vanilla Scout Group-Difficulty pairs:
- (3, 0) Scout
- (3, 3) Charger Scout
- (3, 4) Shadow Scout
- (3, 5) Zoomer Scout
- (3, 6) Nightmare Scout

**GroupType**
- Type: eEnemyGroupType (enum)
```
Hibernate,
PureSneak,
Detect,
PureDetect,
Patrol,
Awake,
Hunter
```

**Difficulty**
- Type: eEnemyRoleDifficulty (enum)
```
Easy,
Medium,
Hard,
MiniBoss,
Boss,
MegaBoss,
Biss,
Buss
```

**AreaIndex**\
If -1, use all areas in zone. Otherwise use specific area (starts at 0).
- Type: int
- Default: -1

**AreaBlacklist**\
An array of areas to ignore when AreaIndex is -1. Example: the elevator room in Zone_0.
- Type: int[]

**Count**\
Position for scout(s) to spawn at.
- Fallback: `SpawnScouts`-nested (priority). General field (accepted).
- Type: int

**Position**\
If used, must be on valid nav mesh.
- Type: Vector3
- Default: (0, 0, 0)

**WorldEventObjectFilter**
- Alt. Name: SpecialText
- Position Fallback: Position
  - If Position is zero and WorldEventObjectFilter is not empty, exists, and is enabled, then use the position of the world event object instead.
- Type: string

</details>

## SaveCheckpoint
Kind of buggy, I don't recommend using. 
```jsonc
{
  "Type": 10021 // SaveCheckpoint
}
```

## MoveExtractionWorldPosition
An event to move the extraction scan to anywhere in the level.
- Network-synced
```jsonc
{
  "Type": 10022, // MoveExtractionWorldPosition
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "WorldEventObjectFilter": ""
}
```
**WorldEventObjectFilter**
- Alt. Name: SpecialText
- Position Fallback: Position
  - If Position is zero and WorldEventObjectFilter is not empty, exists, and is enabled, then use the position of the world event object instead.
- Type: string

## SetBlackoutEnabled
Toggle to disable/enable all terminals, weakdoor buttons, hacklocks, HSU activators, and labs displays in the level. Does not change the light state.
- Network-synced
```jsonc
{
  "Type": 10023, // SetBlackoutEnabled
  "Enabled": true
}
```

# Hirnu's Events

<details>
  <summary><b>TERM_COMMAND enum</b></summary>
  
```
None = 0,
Help = 1,
Commands = 2,
Cls = 3,
Exit = 4,
Open = 5,
Close = 6,
Activate = 7,
Deactivate = 8,
EmptyLine = 9,
InvalidCommand = 10,
DownloadData = 11,
ViewSecurityLog = 12,
Override = 13,
DisableAlarm = 14,
Locate = 15,
ActivateBeacon = 16,
Find = 17,
ShowList = 18,
Query = 19,
Ping = 20,
ReactorStartup = 21,
ReactorVerify = 22,
ReactorShutdown = 23,
WardenObjectiveSpecialCommand = 24,
TerminalUplinkConnect = 25,
TerminalUplinkVerify = 26,
TerminalUplinkConfirm = 27,
ListLogs = 28,
ReadLog = 29,
Start = 30,
TryUnlockingTerminal = 31,
WardenObjectiveGatherCommand = 32,
TerminalCorruptedUplinkConnect = 33,
TerminalCorruptedUplinkVerify = 34,
TimedConnectionSend = 35,
TimedConnectionVerify = 36,
UsedCommand = 37,
UniqueCommand1 = 38,
UniqueCommand2 = 39,
UniqueCommand3 = 40,
UniqueCommand4 = 41,
UniqueCommand5 = 42,
Info = 43,
MAX_COUNT = 44
```

</details>

## AddTerminalCommand
Add commands to a terminal mid-level. Enables adding more than five commands to a terminal!
- AllowArrayableGlobalIndex
- Arrayable[WEE_AddTerminalCommand]
```jsonc
{
  "Type": 10024, // AddTerminalCommand
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "AddTerminalCommand": {
    "TerminalIndex": 0,
    "CommandNumber": 0,
    "Command": "",
    "CommandDesc": 0,
    "AutoIndentCommandDesc": false,
    "PostCommandOutputs": [],
    "CommandEvents": [],
    "ProgressWaitBeforeEvents": false,
    "SpecialCommandRule": 0
  }
}
```

<details>
  <summary><b>Fields (expand)</b></summary>

Note that as of the current version, commands added by this event persist through checkpoints and host migration. Late-join players will neither be able to see or input custom commands nor execute clientside events.

**AddTerminalCommand**
- Alt. Name: AddCommand

**TerminalIndex**\
Index of the terminal in the zone. Starts at 0.
- Type: int
- Default: 0

**Command**\
Can't contain spaces or be empty.
- Type: string

**CommandNumber**\
Is internally incremented by 50 to not overlap with the vanilla TERM_Command enum, which has an underlying type of a byte. So you should not exceed 205.
- Type: int
- Default: 6

**CommandDesc**\
Can be left empty.
- Type: LocaleText

**AutoIndentCommandDesc**\
AWO did not previously indent the command description.
- Type: bool
- Default: false

**PostCommandOutputs**
- Type: List[TerminalOutput]

**CommandsEvents**\
Has the same behavior and bugs as vanilla terminal command events with the ChainPuzzle field used.\
Note that chained puzzles activated by this event may be incompatible with [ExtraChainedPuzzleCustomization](https://thunderstore.io/c/gtfo/p/Inas07/ExtraChainedPuzzleCustomization/).
- Type: List[WardenObjectiveEventData]

**ProgressWaitBeforeEvents**\
AWO did not previously add the three second wait after inputting a terminal command.
- Type: bool
- Default: false

**SpecialCommandRule**\
Repeatability of the terminal command. Same as vanilla.
- Type: TERM_CommandRule (enum)
- Default: "Normal"
- Accepted Values:
  - Normal
  - OnlyOnce
  - OnlyOnceDelete

</details>

## HideTerminalCommand
Hide or delete commands, similiar to the vanilla event.
- AllowArrayableGlobalIndex
- Arrayable[WEE_HideTerminalCommand]
```jsonc
{
  "Type": 10025, // HideTerminalCommand
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "HideTerminalCommand": {
    "TerminalIndex": 0,
    "CommandEnum": 0,
    "CommandNumber": 0,
    "DeleteCommand": false
  }
}
```
Note that there may be some issues when hiding AWO-added commands (prefer deleting).
<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**HideTerminalCommand**
- Alt. Name: HideCommand

**TerminalIndex**\
Index of the terminal in the zone. Starts at 0.
- Type: int
- Default: 0

**CommandEnum**\
Use this field only for vanilla terminal commands. Is mutually exclusive with CommandNumber.
- Type: TERM_Command (enum: byte)
- Default: "None"

**CommandNumber**\
Is internally incremented by 50. Use this field only for AWO-added terminal commands. Is mutually exclusive with CommandEnum.
- Type: int
- Default: 0

**DeleteCommand**\
Deletes the command from the terminal.
- Type: bool
- Default: false

</details>

## UnhideTerminalCommand
An event to unhide commands on a terminal.
- AllowArrayableGlobalIndex
- [WEE_UnhideTerminalCommand]
```jsonc
{
  "Type": 10026, // UnhideTerminalCommand
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,  
  "UnhideTerminalCommand": {
    "TerminalIndex": 0,
    "CommandNumber": 0,
    "CommandEnum": 0
  }
}
```

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**UnhideTerminalCommand**
- Alt. Name: UnhideCommand

**TerminalIndex**\
Index of the terminal in the zone. Starts at 0.
- Type: int
- Default: 0

**CommandEnum**\
Use this field only for vanilla terminal commands. Is mutually exclusive with CommandNumber.
- Type: TERM_Command (enum: byte)
- Default: "None"

**CommandNumber**\
Is internally incremented by 50. Use this field only for AWO-added terminal commands. Is mutually exclusive with CommandEnum.
Type: int
- Default: 0

</details>

## AddChainPuzzleToSecurityDoor 
An event to add chained puzzles to a security door mid-level. You can even swap the current chained puzzle with a new one, similiar to R7D1 and R8D2.
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 10027, // AddChainPuzzleToSecurityDoor
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "ChainPuzzle": 0,
  "SpecialNumber": -1
}
```
May be incompatible with [ExtraChainedPuzzleCustomization](https://thunderstore.io/c/gtfo/p/Inas07/ExtraChainedPuzzleCustomization/).\
If you are executing this event on the same door that triggered it, make sure to add a delay of any length. Failure to do so can cause the door state to be set incorrectly, causing several other issues. (Note: the event may still fail regardless of delay in some circumstances.)

<details>
  <summary><b>More info (expand)</b></summary>
If you run a door-related AWO event on any state-change event (e.g. EventsOnApproach, EventsOnDoorScanDone), it will set the state that it was going to originally as last status instead of the locked state. This can cause bugs like being unable to use an Unlock event to unlock the door, because its LastStatus is Unlocked despite its State being Locked (and the WorldEventManager won't Unlock a door with LastStatus set to Unlocked).
</details>
<br>

**SpecialNumber**\
Use this field instead of ChainPuzzle when being used in a terminal command. Both fields cannot be used at the same time.
- Type: int
- Default: -1

# Dinorush's Events
## SetActiveEnemyWave
An event to add, modify, or remove blood doors.
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 10028, // SetActiveEnemyWave
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "ActiveEnemyWave": {
    "HasActiveEnemyWave": false,
    "EnemyGroupInfrontOfDoor": 0,
    "EnemyGroupInArea": 0,
    "EnemyGroupsInArea": 0
  }
}
```
Identical to how you would set up a blood door in your LevelLayout datablocks.
<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**HasActiveEnemyWave**\
Sets up door as a blood door, or removes it from the door.
- Type: bool

**EnemyGroupInfrontOfDoor**\
10cc typo moment. References an EnemyGroup datablock to spawn right behind the door.
- Type: uint

**EnemyGroupInArea**\
References an EnemyGroup datablock to spawn further back into the area behind the door.
- Type: uint

**EnemyGroupsInArea**\
Determines how many times the EnemyGroupInArea should be spawned.
- Type: int

</details>

## GiveResource
An event to give resources to players.
```jsonc
{
  "Type": 10029, // GiveResource
  "GiveResource": {
    "Health": 0.0,
    "MainAmmo": 0.0,
    "SpecialAmmo": 0.0,
    "ToolAmmo": 0.0,
    "PlayerFilter": [0, 1, 2, 3],
    "FullTeamOverflow": true,
    "UseLocation": false,
    "IncludeSupplyEfficiency": false
  }
}
```
<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Health**\
Gives health, where 1.0 = 100% health.
- Type: float

**MainAmmo**\
Gives ammo to the main weapon, where 1.0 = x5 ammo pack uses.
- Type: float

**SpecialAmmo**\
Gives ammo to the special weapon, where 1.0 = x5 ammo pack uses.
- Type: float

**ToolAmmo**\
Gives ammo to the tool, where 1.0 = x5 tool pack uses.
- Type: float

**PlayerFilter**\
List of players to give resources to. Gets the Xth player to join the lobby to give resources to.
- Type: List[PlayerIndex]
- Default: [0, 1, 2, 3]

**FullTeamOverflow**\
Useful if you're using GiveResource and want to support extended players from LobbyExpansion. Only works if the number of players in the lobby is at least five and the first four players are PlayerFilter.
- Type: bool
- Default: true

**UseLocation**\
Give resources only if players are in the specified location.
- Type: bool
- Default: false

**IncludeSupplyEfficiency**\
Applies player's respective booster effects for ammo and health gain (AmmoSupport and HealSupport).
- Type: bool
- Default: false

</details>

## ForceResetChainPuzzle
An event to reset chained puzzles, removing all scan progress and requiring them to be completed again. Positions do not change.
```jsonc
{
  "Type": 10030, // ForceResetChainPuzzle
  "ChainPuzzle": 0,  
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Enabled": true,
  "SpecialNumber": -1
}
```
When resetting a security door alarm, use DimensionIndex/Layer/LocalIndex. When resetting a chained puzzle, elsewhere, use ChainPuzzle/SpecialNumber.\
When ChainPuzzle or SpecialNumber are used, this event only completes the first active, matching chained puzzle (FIFO). For example, if two chained puzzles with ID 4 are active, then the first scan that was activated will be the one that is completed.

**Enabled**\
If the chained puzzle are currently active and Enabled is true, resets back to the first scan and remains active. Otherwise, all scans are reset and shut off completely. Persistent/Error alarms are not disabled if the puzzle is shut off in this way and may be triggered again.
- Type: bool
- Default: true

**SpecialNumber**\
Use this field instead of ChainPuzzle when being used in a terminal command. Both fields cannot be used at the same time.
- Type: int
- Default: -1
