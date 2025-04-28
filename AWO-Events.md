# List of AWO Events
## Flow's Events
### CloseSecurityDoor
Note that opening the door again will trigger any EventsOnOpen.
```jsonc
{
  "Type": 10000,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "CleanUpEnemiesBehind": true
}
```

### LockSecurityDoor
```jsonc
{
  "Type": 10001,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "SpecialText": 0 
}
```
<b>LocaleText:</b> `SpecialText`\
`SpecialText` -- Add custom text to the locked door.

### SetDoorInteraction
```
  - forgor idk?
```

### TriggerSecurityDoorAlarm
```jsonc
{
  "Type": 10003,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0
}
```

### SolveSecurityDoorAlarm
Clears the alarm on the door, not the active chained puzzle.
```jsonc
{
  "Type": 10004,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0
}
```

### StartReactor
```jsonc
{
  "Type": 10005,
  "Layer": 0
}
```

### ModifyReactorWaveState
```jsonc
{
  "Type": 10006,
  "Layer": 0,
  "Reactor": {
    "State": "Intro", // Accepted enums: Intro, Wave, Verify
    "Wave": 1,        // New wave index, starts from 1
    "Progress": 0.0   // New wave progress, from 0.0 ~ 1.0
  }
}
```

### ForceCompleteReactor
```jsonc
{
  "Type": 10007,
  "Layer": 0
}
```

### ForceCompleteLevel
```jsonc
{
  "Type": 10008
}
```

### ForceFailLevel
```jsonc
{
  "Type": 10009
}
```

### Countdown
If using this event in "EventsOnElevatorLand", add a small delay.\
Starting a new `Countdown`, `Countup`, or `CustomHudText` will terminate the previous one, and will not execute anymore of its events.
```jsonc
{
  "Type": 10010,
  "Duration": 10.0,
  "Countdown": {  
    "TitleText": 0,
    "TimerColor": "red",
    "EventsOnProgress": [],
    "EventsOnDone": []
  }
}
```
```
"EventsOnProgress": [
  {
    "Progress": 0.0,  // clamped range from 0.0 - 1.0
    "Events": []      
  }
]
```
<b>Fallbacks:</b> `Duration`\
<b>LocaleText:</b> `TitleText`\
`TitleText` proxies `TimerText`.\
`TimerColor` -- Accepts most hmtl colors or hex values.

### SetLevelFailCheckEnabled
If `Enabled` is false, the level will not end even if all players are downed.
```jsonc
{
  "Type": 10011,
  "Enabled": true
}
```

### SetLevelFailWhenAnyPlayerDowned
If `Enabled` is true, insta-fail the level when any player goes down.
```jsonc
{
  "Type": 10012,
  "Enabled": true
}
```

### KillAllPlayers
```jsonc
{
  "Type": 10013
}
```

### KillPlayersInZone
```jsonc
{
  "Type": 10014,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0
}
```

### SolveSingleObjectiveItem
```
  - obsolete?
```

### SetLightDataInZone
```jsonc
{
  "Type": 10016,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "SetZoneLight": {
    "Type": "SetZoneLightData", // Accepted enums: RevertToOriginal, SetZoneLightData
    "LightDataID": 69,
    "TransitionDuration": 1.0,
    "Seed": 0
  }
}
```
`LightDataID` -- LightSettingsDB id to change zone lights to.\
`Seed` -- 0 means it's random each time the event executes.

### AlertEnemiesInZone
```jsonc
{
  "Type": 10017,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Enabled": true,
  "SpecialNumber": -1
}
```
`SpecialNumber` -- If -1, use all areas in zone. Otherwise use specific area.

### CleanupEnemiesInZone
```jsonc
{
  "Type": 10018,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "CleanupEnemies": {
    "Type": "Despawn", // Accepted enums: Despawn, Kill
    "AreaIndex": -1,
    "IncludeHibernate": true,
    "IncludeAggressive": true,
    "IncludeScout": true,
    "ExcludeEnemyID": [],
    "IncludeOnlyID": []
  }
}
```
`AreaIndex` --  If -1, use all areas in zone. Otherwise use specific area.

### SpawnHibernateInZone
Will attempt to spawn hibernates 3.5 meters from players and 2.3 meters from other enemies.
\
Originally added by Inas.
```jsonc
{
  "Type": 10019,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Enabled": true,
  "SpawnHibernates": {
    "AreaIndex": -1,
    "EnemyID": 0,
    "Count": 1,
    "Position": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Rotation": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    }
  },
  "WorldEventObjectFilter": ""
}
```
<b>Fallbacks:</b> `Count`, `Position`, `WorldEventObjectFilter`\
<b>Position Fallbacks:</b> `Position`, `WorldEventObjectFilter`\
`Enabled` -- If true after 5 failed attempts spawning a hibernate, cope and spawn it anyways.\
`AreaIndex` --  If -1, use all areas in zone. Otherwise use specific area.\
`Position` and `Rotation` are used when Count is 1, otherwise its random.

### SpawnScoutInZone
Originally added by Inas.
```jsonc
{
  "Type": 10020,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "SpawnScouts": {
    "GroupType": 3,
    "Difficulty": 0,
    "AreaIndex": -1,
    "Count": 1
  },
  "WorldEventObjectFilter": ""
}
```
<b>Fallbacks:</b> `Count`\
<b>Position Fallbacks:</b> `Position`, `WorldEventObjectFilter`\
`AreaIndex` --  If -1, use all areas in zone. Otherwise use specific area.

### SaveCheckpoint
Kinda buggy, don't recommend. 
```jsonc
{
  "Type": 10021
}
```

### MoveExtractionWorldPosition
```jsonc
{
  "Type": 10022,
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "WorldEventObjectFilter": ""
}
```
<b>Position Fallbacks:</b> `Position`, `WorldEventObjectFilter`

### SetBlackoutEnabled
Does not change the light state, only makes things inaccessible. Includes: Terminal, WeakDoor Button, HackLock, HSUActivator, LabDisplays.
```jsonc
{
  "Type": 10023,
  "Enabled": true
}
```

## Hirnu's Events
### AddTerminalCommand
May be incompatible with Inas's `ExtraChainedPuzzleCustomization`.\
Enables adding more than 5 terminal commands to a terminal!
```jsonc
{
  "Type": 10024,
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
<b>LocaleText:</b> `CommandDesc`\
Pretty much identical to adding a terminal command in LevelLayoutDB.\
`CommandNumber` --  Internally incremented by +50. Is a byte so probably cannot exceed like 205 (out of 255).

### HideTerminalCommand
Can be used to hide custom commands defined in LevelLayoutDB as well.\
Might have some trouble when hiding AWO-added commands.
```jsonc
{
  "Type": 10025,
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
Note that `CommandEnum` and `CommandNumber` are mutually exclusive!\
`CommandEnum` -- Use to hide vanilla commands.\
`CommandNumber` -- Use to hide commands added by AWO.\
`DeleteCommand` -- Deletes the command from the terminal.\
List of TERM_Command enums, for your convenience (byte values):

<details>
  <summary>(Expand)</summary>
<br>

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


### UnhideTerminalCommand
Can be used to unhide custom comamnds defined in LevelLayoutDB as well. \
Might have some trouble when unhiding AWO-added commands.
```jsonc
{
  "Type": 10026,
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
Note that `CommandEnum` and `CommandNumber` are mutually exclusive!\
`CommandEnum` -- Use to hide vanilla commands.\
`CommandNumber` -- Use to hide commands added by AWO.

### AddChainPuzzleToSecurityDoor 
May be incompatible with Inas's `ExtraChainedPuzzleCustomization`.
```jsonc
{
  "Type": 10027,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "ChainPuzzle": 0,
  "SpecialNumber": -1
}
```
<b>Fallbacks:</b> `ChainPuzzle`, `SpecialNumber`

## Amor's Events
### NestedEvent
Useful for multi-conditioned events, organization, or checking a condition after a delay.\
Execute all events without any randomization.
```jsonc
{
  "Type": 20000,
  "NestedEvent": {
    "Type": "ActivateAll",
    "EventsToActivate": []
  }
}
```
Randomly execute events in a uniform fashion: each event has an equal chance of being selected. Somewhat redundant now. 
```jsonc
{
  "Type": 20000,
  "NestedEvent": {
    "Type": "RandomAny", 
    "MaxRandomEvents": 1,
    "AllowRepeatsInRandom": false,
    "EventsToActivate": []
  }
}
```
`MaxRandomEvents` -- Number of events in `EventsToActivate` to randomly select. The lower number of total events or `MaxRandomEvents` will be what's used.\
`AllowRepeatsInRandom` -- Allow events to be rerolled when randomly selecting.\
\
Randomly execute groups of events in a weighted fashion. It's easier to visualize this as spinning a gameshow wheel.
```jsonc
{
  "Type": 20000,
  "NestedEvent": {
    "Type": "RandomWeighted", // Accepted enums: ActivateAll, RandomAny, RandomWeighted.
    "MaxRandomEvents": 1, 
    "AllowRepeatsInRandom": false,
    "EventsToActivate": [],
    "WheelOfEvents": [
      {
        "DebugName": "",
        "Weight": 0.0,
        "RepeatCount": 1,
        "IsInfinite": false,
        "Events": []
      }
    ]
  }
}
```
`Type` -- Default is "ActivateAll".\
`MaxRandomEvents` -- Amount of times to spin the wheel.\
`AllowRepeatsInRandom` -- If true, don't remove groups from the wheel after selection.\
`EventsToActivate` -- Events here can be executed too. `Trigger` 0/1 (None/OnStart) is before spinning wheel, 2 (OnMid) is after each wheel spin, 3 (OnEnd) is after wheel is done spinning.\
`DebugName` -- Purely for dev debugging purposes.\
`Weight`-- Can be any positive number. The total weight is cummulative. Example: you have four groups with weights of 50, 50, 25, 25 with a total weight of 150. Groups 1 and 2 would have a weight of 50/150 (1/3) and Groups 3 and 4 would have a weight of 25/150 (1/6)\
`RepeatCount` -- Number of times a group can be selected if both `AllowRepeatsInRandom`and `IsInfinite` are false.

### StartEventLoop
```jsonc
{
  "Type": 20001,
  "EventLoop": {
    "LoopIndex": 0,
    "LoopDelay": 1.0,
    "LoopCount": -1,
    "EventsToActivate": []
  }
}
```
`EventLoop` proxies `StartEventLoop`.\
`LoopDelay` -- Cannot be less than 1.0 second!\
`LoopCount` -- If -1, repeat infinitely. 

### StopEventLoop
```jsonc
{
  "Type": 20002,
  "Count": 0
}
```
`Count` -- Stop specified EventLoop index. -1 stops all event loops.

### TeleportPlayer
<i>Should</i> play the warp sound event if its specified in RundownDB.
```jsonc
{
  "Type": 20003,
  "DimensionIndex": 0,
  "Duration": 0.0,
  "TeleportPlayer": {
    "PlayerFilter": [],
    "PlayWarpAnimation": true,
    "FlashTeleport": false,
    "WarpSentries": true,
    "WarpBigPickups": true,
    "SendBPUsToHost": false,
    "Player0Position": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Player0LookDir": 0, // 0 forward, 1 left, 2 right, 3 backward, 4 retain current look direction
    "Player1Position": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Player1LookDir": 0,
    "Player2Position": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Player2LookDir": 0,
    "Player3Position": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Player3LookDir": 0
  }
}
```
`DimensionIndex` - REQUIRED! If teleporting players to multiple dimensions, you'll have to have multiple events.\
`PlayerFilter` -- List of players to TP. Accepted values: [0, 1, 2, 3] (default is no players!) Gets the Xth players in the lobby from left to right to warp.\
`FlashTeleport` -- Return specified players to their original positions before warping, after `Duration`.\
`WarpBigPickups` -- Will warp big pickup items if they are dropped on ground, and number of players teleporting = lobby size. Randomly picks players to send each big pickup item to. Won't warp BPUs if `FlashTeleport` is true.\
`SendBPUsToHost` -- Send all big pickup items to host, instead.

### InfectPlayer
```jsonc
{
  "Type": 20004,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Duration": 0.0,
  "InfectPlayer": {
    "PlayerFilter": [0, 1, 2, 3],
    "InfectionAmount": 0.0,
    "InfectOverTime": false,
    "UseZone": false
  }
}
```
`PlayerFilter` - Default is all players.\
`InfectionAmount` --  Can be positive or negative! Value between 0.0 - 100.0. Is internally divided by 100 (as pInfection is a percentage). Adds to current infection level.

### DamagePlayer
```jsonc
{
  "Type": 20005,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Duration": 0.0,
  "DamagePlayer": {
    "PlayerFilter": [0, 1, 2, 3],
    "DamageAmount": 0.0,
    "DamageOverTime": false,
    "UseZone": false
  }
}
```
`PlayerFilter` - Default is all players.\
`DamageAmount` - Can be positive or negative! Value between 0.0 - 100.0. Is internally divided by 4 (as Health is actually 25). You can kill and heal players with this.


### RevivePlayer
```jsonc
{
  "Type": 20006,
  "RevivePlayer": {
    "PlayerFilter": [0, 1, 2, 3]
  }
}
```
All players is default, so optional if you want to only revive certain players for some reason...?
```jsonc
{
  "Type": 20006
}
```

### AdjustAWOTimer
```jsonc
{
  "Type": 20007,
  "Duration": 0.0
}
```
```jsonc
{
  "Type": 20007,
  "AdjustTimer": {
    "Duration": 0.0,
    "Speed": 0.0,
    "UpdateTitleText": false,
    "TitleText": 0,
    "UpdateBodyText": false,
    "BodyText": 0,
    "UpdateColor": false,
    "TimerColor": "red"
  }
}
```
<b>Fallbacks:</b> `Duration`\
`UpdateBodyText` proxies `UpdateText`.\
`BodyText` proxies `CustomText`.\
`Speed` -- Can be positive or negative. Does nothing for `Countdown`.\
`UpdateColor` -- Will override to true if `UpdateBodyText` is true and `BodyText` is not empty (arbitrary older datablocks backwards compatibility).\
`TimerColor` -- Accepts most hmtl colors or hex values.


### Countup
If you're familiar with Lockout 2 E1's heat gimmick, this is similar to that! If using this event in "EventsOnElevatorLand", add a small delay.\
Starting a new `Countdown`, `Countup`, or `CustomHudText` will terminate the previous one, and will not execute anymore of its events.
```jsonc
{
  "Type": 20008,
  "Duration": 10.0,
  "Countup": {
    "StartValue": 0.0,
    "Speed": 1.0,
    "TitleText": 0,
    "BodyText": "[COUNTUP]",
    "TimerColor": "red",
    "DecimalPoints": 0,
    "EventsOnProgress": [],
    "EventsOnDone": []
  }
}
```
```
"EventsOnProgress": [
  {
    "Progress": 0.0,  // clamped range from 0.0 - 1.0
    "Events": []      
  }
]
```
<b>Fallbacks:</b> `Duration`\
<b>LocaleText:</b> `TimerText`, `BodyText`\
`TitleText` proxies `TimerText`.\
`BodyText` proxies `CustomText`.\
`BodyText` -- MUST include [COUNTUP] to add the counter element! [CMAX] is optional.\
`TimerColor` -- Accepts most hmtl colors or hex values.

### ForceCompleteChainPuzzle
Force completes the first active, matching chained puzzle (FIFO). 
```jsonc
{
  "Type": 20009,
  "ChainPuzzle": 0,
  "Count": 0,
  "SpecialNumber": -1
}
```
<b>Fallbacks:</b> `ChainPuzzle`, `SpecialNumber`\
`Count` -- Force complete X number of scans, if not 0.

### SpawnNavMarker
Spawning a new nav marker.
```jsonc
{
  "Type": 20010,
  "Duration": 0.0,
  "Count": 0, 
  "Enabled": true, 
  "Position": {
    "x": 0,
    "y": 0,
    "z": 0
  },
  "NavMarker": {
    "Style": 10,
    "Title": 0,
    "Color": "#b36ff6", 
    "UsePin": true
  },
  "WorldEventObjectFilter": ""
}
```
Hiding a nav marker
```jsonc
{
  "Type": 20010,
  "Count": 0, 
  "Enabled": false
}
```
<b>LocaleText:</b> `Title`\
<b>Position Fallbacks:</b> `Position`, `WorldEventObjectFilter`\
`Duration` -- If not 0, will fade out and delete after X seconds. Referencing the index again will spawn a new nav marker.\
`Count` -- Index of nav marker to hide/unhide.\
`Style` -- This is a flag enum. So recommend using the enum names unless you know what you're doing.\
`Title` -- Only shown depending on the `Style`.\
`Color` -- Accepts most hmtl colors or hex values. By default is the R8 purple world event nav marker color. The green objective item color is ``#60A226``\
`UsePin` -- Add the little white dot at the bottom of the nav marker.\
For your convenience, here are the NavMarkerOption flag enums (ulong values):

<details>
  <summary>(Expand)</summary>
<br>

```
Empty = 0uL,
Player = 1uL,
Waypoint = 2uL,
EdgeArrow = 4uL,
Distance = 8uL,
Title = 0x10uL,
Selection = 0x20uL,
Ping = 0x40uL,
Enemy = 0x80uL,
DroneDiscovery = 0x100uL,
LookAt = 0x200uL,
Ammo = 0x400uL,
Health = 0x800uL,
Loot = 0x1000uL,
Terminal = 0x2000uL,
Caution = 0x4000uL,
HSU = 0x8000uL,
Door = 0x10000uL,
PlayerInCompass = 0x20000uL,
Sign = 0x40000uL,
ResourceLocker = 0x80000uL,
ResourceBox = 0x100000uL,
Generator = 0x200000uL,
Disinfection = 0x400000uL,
CarryItem = 0x800000uL,
BulkheadMain = 0x1000000uL,
BulkheadSecondary = 0x2000000uL,
BulkheadThird = 0x4000000uL,
Consumables = 0x8000000uL,
ObjectivePickup = 0x10000000uL,
ToolRefill = 0x20000000uL,
SecurityDoor = 0x40000000uL,
BulkheadDoor = 0x80000000uL,
ApexDoor = 0x100000000uL,
BloodDoor = 0x200000000uL,
SecurityDoorCheckpoint = 0x400000000uL,
BulkheadDoorCheckpoint = 0x800000000uL,
ApexDoorCheckpoint = 0x1000000000uL,
BloodDoorCheckpoint = 0x2000000000uL,
BulkheadDC = 0x4000000000uL,
PlayerTitle = 0x11uL,
EdgeArrowTitle = 0x14uL,
EdgeArrowTitlePing = 0x54uL,
PlayerTitleDistance = 0x19uL,
WaypointTitle = 0x12uL,
WaypointTitleDistance = 0x1AuL,
WaypointTitleDistancePing = 0x5AuL,
WaypointPing = 0x42uL,
SelectionTitleDistance = 0x38uL,
LookatDistance = 0x208uL,
LookatTitleDistance = 0x218uL,
EnemyDistance = 0x88uL,
EnemyTitleDistance = 0x98uL,
AmmoDistance = 0x408uL,
AmmoTitleDistance = 0x418uL,
HealthDistance = 0x808uL,
HealthTitleDistance = 0x818uL,
LootDistance = 0x1008uL,
LootTitleDistance = 0x1018uL,
TerminalDistance = 0x2008uL,
TerminalTitleDistance = 0x2018uL,
CautionDistance = 0x4008uL,
CautionTitleDistance = 0x4018uL,
HSUDistance = 0x8008uL,
HSUTitleDistance = 0x8018uL,
DoorDistance = 0x10008uL,
DoorTitleDistance = 0x10018uL,
SignDistance = 0x40008uL,
SignTitleDistance = 0x40018uL,
ResourceLockerDistance = 0x80008uL,
ResourceLockerTitleDistance = 0x80018uL,
ResourceBoxDistance = 0x100008uL,
ResourceBoxTitleDistance = 0x100018uL,
GeneratorDistance = 0x200008uL,
GeneratorTitleDistance = 0x200018uL,
DisinfectionDistance = 0x400008uL,
DisinfectionTitleDistance = 0x400018uL,
CarryItemDistance = 0x800008uL,
CarryItemTitleDistance = 0x800018uL,
BulkheadMainTitleDistance = 0x1000018uL,
BulkheadSecondaryTitleDistance = 0x2000018uL,
BulkheadThirdTitleDistance = 0x4000018uL,
ConsumableTitleDistance = 0x8000018uL,
ObjectivePickupDistance = 0x10000018uL,
ToolRefillDistance = 0x20000018uL,
SecurityDoorDistance = 0x40000018uL,
BulkheadDoorDistance = 0x80000018uL,
ApexDoorDistance = 0x100000018uL,
BloodDoorDistance = 0x200000018uL,
SecurityDoorCheckpointDistance = 0x400000018uL,
BulkheadDoorCheckpointDistance = 0x800000018uL,
ApexDoorCheckpointDistance = 0x1000000018uL,
BloodDoorCheckpointDistance = 0x2000000018uL,
BulkheadDCDistance = 0x4000000018uL
```

</details>

### ShakeScreen
Your mileage may vary.
```jsonc
{
  "Type": 20011,
  "Duration": 0.0,
  "CameraShake": {
    "Radius": 0.0,
    "Amplitude": 0.0,
    "Frequency": 0.0,
    "Directional": true
  }
}
```
<b>Fallbacks:</b> `Duration`

### StartPortalMachine
```jsonc
{
  "Type": 20012,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Enabled": true,
  "Portal": {
    "TargetDimension": 1,
    "TeleportDelay": 5.0,
    "PreventPortalWarpTeamEvent": false
  }
}
```
`Enabled` -- If false, don't auto start portal.

### SetSuccessScreen
For changing the success screen mid-level.
```jsonc
{
  "Type": 20013,
  "SuccessScreen": {
    "Type": "SetSuccessScreen",
    "CustomSuccessScreen": 0,
  }
}
```
For flashing a fake screen. TLDR it's super jank, and you can return everyone back to the lobby with it. Don't recommend using lol.
```jsonc
{
  "Type": 20013,
  "Duration": 0.0,
  "SuccessScreen": {
    "Type": "FlashFakeScreen",
    "FakeEndScreen": "CMP_EXPEDITION_SUCCESS", // Notable end screens: CMP_EXPEDITION_SUCCESS, CMP_EXPEDITION_FAIL 
  }
}
```
<b>WinScreen:</b> `CustomSuccessScreen`\
`CustomSuccessScreen` -- Accepts: 0 = Default, 1 = Resources Expended, 2 = Signal Lost, 3 = Stack Empty, or a prefab path string to a custom screen!

<details>
  <summary>(Fuck around and find out)</summary>
<br>

```
CMP_NONE,
CMP_EMPTY,
CMP_LOGOS,
CMP_BUGHUNTERS,
CMP_BELOWSPEC,
CMP_EULA,
CMP_INTRO,
CMP_START,
CMP_RUNDOWN,
CMP_RUNDOWN_NEW,
CMP_SETTINGS,
CMP_JOIN,
CMP_GEAR,
CMP_LOADOUT,
CMP_MAP,
CMP_PLAYERDETAILS,
CMP_GEARDETAILS,
CMP_EXPEDITION_SUCCESS,
CMP_EXPEDITION_FAIL,
CMP_INTEL,
CMP_MATCHMAKING,
CMP_OBJECTIVES,
CMP_CREDITS
```

</details>

### PlaySubtitles
Play and synchronize voice lines without needing a sound event.
```jsonc
{
  "Type": 20014,
  "Duration": 4.0,
  "SoundSubtitle": 0
}
```
<b>LocaleText:</b> `SoundSubtitle`\
Displays subtitles two newlines at a time for the `Duration`.

### MultiProgression

<details>
  <summary>(Image)</summary>
<br>

![mps in my b4](https://github.com/user-attachments/assets/1997f657-e707-4ee3-8bcc-dd4a0767dc08)

</details>

Adding a new MP. Can define as many at one time as desired.
```jsonc
{
  "Type": 20015,
  "Layer": 0,
  "MultiProgression": [
    {
      "CustomSubObjectiveHeader": 0,
      "CustomSubObjective": 0,
      "Index": 0,
      "Priority": 1,
      "Layer": 0,
      "IsLayerIndependent": true,
      "OverrideTag": 0
    }
  ]
}
```
Updating text for a MP.
```jsonc
{
  "Type": 20015,
  "MultiProgression": [
    {
      "CustomSubObjectiveHeader": 0,
      "CustomSubObjective": 0,
      "Index": 0,
      "OverrideTag": 0
    }
  ]
}
```
Removing a MP: Set both `CustomSubObjectiveHeader` and `CustomSubObjective` to 0.
```jsonc
{
  "Type": 20015,
  "MultiProgression": [
    {
      "CustomSubObjectiveHeader": 0,
      "CustomSubObjective": 0,
      "Index": 0
    }
  ]
}
```
<b>LocaleText:</b> `CustomSubObjectiveHeader`, `CustomSubObjective`, `OverrideTag`\
<b>Fallbacks:</b> `Layer` -- If set in non-nested, will use that layer for all nested fields.\
`Index` -- Required!\
`IsLayerIndependent` -- If false, that MP will hide/unhide itself from the hud depending on what layer the local player is in.\
`OverrideTag` -- Default 0 will give [PROGRESSION.\
The TextDB ids for the different layer tags are: PROGRESSION `2804195192`, MAIN `1729980802`, SECONDARY `3356421220`, OVERLOAD `192007757`.

### PlayWaveRoarSound
```jsonc
{
  "Type": 20016,
  "WaveRoarSound": {
    "RoarSound": "Striker", // Accepted enums: Striker, Shooter, Birther, Shadow, Tank, Flyer, Immortal, Bullrush, Pouncer, Striker_Berserk, Shooter_Spread
    "RoarSize": "Small",    // Accepted enums: Small, Medium, Big
    "IsOutside": false
  },
  "Position": {
    "x": 0,
    "y": 0,
    "z": 0
  },
  "WorldEventObjectFilter": ""
```
<b>Position Fallbacks:</b> `Position`, `WorldEventObjectFilter`

### CustomHudText
Basically, the "disable error alarm on terminal" text on the hud. If using this event in "EventsOnElevatorLand", add a small delay.
\
Starting a new `Countdown`, `Countup`, or `CustomHudText` will terminate the previous one, and will not execute anymore of its events.
```jsonc
{
  "Type": 20017,
  "Enabled": true,
  "CustomHudText": {
    "Title": 0,
    "Body": 0
  }
}
```
<b>LocaleText:</b> `Title`, `Body`

### SpecialHudTimer
Basically, the part of the hud used for reactors, chained puzzles, and uplinks. If using this event in "EventsOnElevatorLand", add a small delay.
\
Note that unlike `Countdown`, `Countup`, and `CustomHudText`, starting a new `SpecialHudTimer` will <b>not</b> terminate the previous one.
```jsonc
{
  "Type": 20018,
  "Duration": 10.0,
  "SpecialHudTimer": {
    "Message": 0,
    "Style": "Default", // Accepted enums: Default, Message, Bioscan, Warning, BioscanAlarm
    "Priority": -2, 
    "ShowTimeInProgressBar": true,
    "EventsOnProgress": [],
    "EventsOnDone": []
  }
}
```
```
"EventsOnProgress": [
  {
    "Progress": 0.0,  // clamped range from 0.0 - 1.0
    "Events": []      
  }
]
```
<b>Fallbacks:</b> `Duration`\
<b>LocaleText:</b> `Message`\
`Message` -- Optionally can include [TIMER] or [PERCENT] to show in text.\
`Style` -- Changes the color and flashing of the text and progress bar.\
`Priority` -- In vanilla: Reactor (-1), ChainPuzzles & Downed msg (0), and Uplinks (10). The highest priority message and progress bar will be displayed.

### ForcePlayPlayerDialogue
```jsonc
{
  "Type": 20019,
  "Duration": 0.0,
  "DialogueID": 0,
  "PlayerDialogue": {
    "Type": "Closest",              // Accepted enums: Closest, Specific, Random
    "CharacterID": 0,               // Woods, Dauda, Hackett, Bishop
    "IntensityState": "Exploration" // Accepted enums: Exploration, Stealth, Encounter, Combat
  },
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "WorldEventObjectFilter": ""
}
```
<b>Position Fallbacks:</b> `Position`, `WorldEventObjectFilter`\
`Duration` -- How long to display the dialogue subtitles for. Default 4 seconds.\
`CharacterID` -- Woods (0), Dauda (1), Hackett (2), Bishop (3)\
`IntensityState` -- Some player dialogue events will only play in certain intensity states, or change depending on the state.

### SetTerminalLog
```jsonc
{
  "Type": 20020,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "TerminalLog": {
    "TerminalIndex": 0,
    "Type": "Add", // Accepted enums: Add, Remove          
    "FileName": "",
    "FileContent": 0,
    "FileContentOriginalLanguage": 1,
    "AttachedAudioFile": 0,
    "AttachedAudioByteSize": 0,
    "PlayerDialogToTriggerAfterAudio": 0,
    "EventsOnFileRead": []
  }
}
```
<b>LocaleText:</b> `FileContent`\
`FileContent` -- Maybe probably only compatible with `LogLibrary` if you use a TextDB id.\
`EventsOnFileRead` -- Events will only activate once.

### SetPocketItem

<details>
  <summary>(Image)</summary>
<br>

![john fortnite](https://github.com/user-attachments/assets/306aa03a-ef12-4de3-8f69-2beb8461c6ce)

</details>

Add custom (fake) objective items to the hud. Can define as many at one time as desired.
```jsonc
{
  "Type": 20021,
  "ObjectiveItems": [
    {
      "Index": 0,
      "Count": 1,
      "IsOnTop": true,
      "ItemName": 0,
      "TagType": "Custom", // Accepted enums: Custom, Specific, Random, Closest
      "PlayerIndex": 0,
      "CustomTag": ""
    }
  ]
}
```
Changing the count of an item. 
```jsonc
{
  "Type": 20021,
  "ObjectiveItems": [
    {
      "Index": 0,
      "Count": 2 // sets the count to 2
    }
  ]
}
```
Removing an item.
```jsonc
{
  "Type": 20021,
  "ObjectiveItems": [
    {
      "Index": 0,
      "Count": 0
    }
  ]
}
```
<b>Fallbacks:</b> `Count` -- If set in non-nested, will use that count for all nested fields.\
<b>LocaleText:</b> `ItemName`\
`Index` -- Required!\
`IsOnTop` -- Add the item to the top of the list of objective items, or the bottom.\
`TagType` -- Owner of the item. Does nothing if `PlayerIndex` does not exist in the lobby, or `CustomTag` is empty.

### DoInteractWeakDoorsInZone
```jsonc
{
  "Type": 20022,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Enabled": true
}
```
`Enabled` -- If true, open all weakdoors in zone. If false, close all weakdoors in zone.

### ToggleInteractWeakDoorsInZone
There's a small bug I'm too lazy to fix where in some circumstances the weakdoor buttons can become interactable again. But you can rerun this event to fix it.
```jsonc
{
  "Type": 20023,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Enabled": true
}
```
`Enabled` -- If true, apply `Blackout` to all weakdoors in zone. If false, disable `Blackout` on all weakdoors in zone.