# Advanced Warden Objective
__Flowaria__\
__Hirnukuno__\
__Amorously__

## List of AWO Events
CloseSecurityDoor
```
{
  "Type": 10000, // or "CloseSecurityDoor"
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0,
  "CleanUpEnemiesBehind": true
}
```
\
LockSecurityDoor
```
{
  "Type": 10001, // "LockSecurityDoor"
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0,
  "SpecialText": 0 // Accepts string or text
}
```
\
SetDoorInteraction
```
  - unimplemented?
```
\
TriggerSecurityDoorAlarm
```
{
  "Type": 10003, // "TriggerSecurityDoorAlarm"
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0
}
```
\
SolveSecurityDoorAlarm
```
{
  "Type": 10004, // "SolveSecurityDoorAlarm"
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0
}
```
\
StartReactor
```
{
  "Type": 10005, //"StartReactor"
  "Layer": 0
}
```
\
ModifyReactorWaveState
```
{
  "Type": 10006, // "ModifyReactorWaveState"
  "Layer": 0,
  "Reactor": {
    "State": "Intro", // Intro, Wave, Verify
    "Wave": 1, // New Wave Index, Start from 1
    "Progress": 0.0 // New Wave Progress, 0.0 ~ 1.0
  }
}
```
\
ForceCompleteReactor
```
{
  "Type": 10007, // "ForceCompleteReactor"
  "Layer": 0
}
```
\
ForceCompleteLevel
```
{
  "Type": 10008, // "ForceCompleteLevel"
}
```
\
ForceFailLevel
```
{
  "Type": 10009, // "ForceFailLevel"
}
```
\
Countdown
```
{
  "Type": 10010, // "Countdown"
  "Duration": 60.0,
  "Countdown": {  
    "TimerText": "Time Until Ends:", // Also can use TextDataBlock ID
    "TimerColor": "red",
    "EventsOnProgress": [],
    "EventsOnDone": []
  }
}
```
```
"EventsOnProgress": [
  {
    "Progress": 0.5, // range from 0.0 - 1.0
    "Events": [] // events will only activate once!
  }
]
```
\
SetLevelFailCheckEnabled
```
{
  "Type": 10011, // "SetLevelFailCheckEnabled"
  "Enabled": true
  // If Enabled is false, level does not end even if all players are downed
}
```
\
SetLevelFailWhenAnyPlayerDowned
```
{
  "Type": 10012, // "SetLevelFailWhenAnyPlayerDowned"
  "Enabled": true
}
```
\
KillAllPlayers
```
{
  "Type": 10013, // "KillAllPlayers"
}
```
\
KillPlayersInZone
```
{
  "Type": 10014, // "KillPlayersInZone"
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0
}
```
\
SolveSingleObjectiveItem
```
  - I'm not really sure?
```
\
SetLightDataInZone
```
{
  "Type": 10016, // "SetLightDataInZone"
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 4,
  "SetZoneLight": {
    "Type": "SetZoneLightData", // RevertToOriginal, SetZoneLightData
    "LightDataID": 20,
    "TransitionDuration": 1.0,
    "Seed": 0
    // 0 means it's random each time event has triggered
  }
}
```
\
AlertEnemiesInZone
```
{
  "Type": 10017, // "AlertEnemiesInZone"
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0,
  "Enabled": true, // use weakdoor wakeup mechanism (might fix AlertEnemiesInZone not working, even if there are no weakdoors)
  "SpecialNumber": -1 // -1 means all areas
}
```
\
CleanupEnemiesInZone
```
{
  "Type": 10018, // "CleanupEnemiesInZone"
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0,
  "CleanupEnemies": {
    "Type": "Despawn", // Despawn, Kill
    "AreaIndex": -1, // -1 means all areas
    "IncludeHibernate": true,
    "IncludeAggressive": true,
    "IncludeScout": true,
    "ExcludeEnemyID": [],
    "IncludeOnlyID": []
  }
}
```
\
SpawnHibernateInZone
```
{
  "Type": 10019, // "SpawnHibernateInZone"
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0,
  "Enabled": true, // if true after 5 failed attempts spawning a hibternate, spawn it anyways
  "SpawnHibernates": {
    "AreaIndex": -1, // -1 means random area
    "EnemyID": 0,
    "Count": 1,
    // Position and Rotation is used when Count is 1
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
  }
}
```
\
SpawnScoutInZone
```
{
  "Type": 10020, // "SpawnScoutInZone"
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0,
  "SpawnScouts": {
    "GroupType": 3,
    "Difficulty": 0,
    "AreaIndex": -1,
    "Count": 1
  }
}
```
\
SaveCheckpoint
```
{
  "Type": 10021, // "SaveCheckpoint" (kinda buggy)
}
```
\
MoveExtractionWorldPosition
```
{
  "Type": 10022, // "MoveExtractionWorldPosition"
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "SpecialText": 0 // Optional, use a valid WorldEventObjectFilter's position instead
}
```
\
SetBlackoutEnabled
```
// Does not change the light state, only makes things inaccessible
// Includes: Terminal, WeakDoor Button, HackLock, HSUActivator, LabDisplays
{
  "Type": 10023, // "SetBlackoutEnabled"
  "Enabled": true
}
```

## Hirnu's Events
AddTerminalCommand
```
// May be incompatible with ExtraChainedPuzzleCustomization!
{
  "Type": 10024, // or "AddTerminalCommand"
  "LocalIndex": 0,
  "Dimension": 0,
  "Layer": 0,
  "AddTerminalCommand": {
    "TerminalIndex": 0, // first terminal in zone
    "CommandNumber": 38, // term command enum 
    "Command": "CUSTOM_COMMAND",
    "CommandDesc": "Command defined with AWO 10024 AddTerminalCommand",
    "PostCommandOutputs": [
      {
        "LineType": 0,
        "Output": "Line 1 of output",
        "Time": 0.0
      },
      {
        "LineType": 0,
        "Output": "Line 2 of output",
        "Time": 3.0
      }
    ],
    "CommandEvents": [
      {
        "Type": 0,
        "LocalIndex": 0,
        "Layer": 0,
        "WardenIntel": "IT WORKS :D"
      }
    ],
    "SpecialCommandRule": 0
  }
}
```
\
HideTerminalCommand
```
{
  "Type": 10025, // or "HideTerminalCommand"
  "LocalIndex": 0,
  "Dimension": 0,
  "Layer": 0,
  "HideTerminalCommand": {
    "TerminalIndex": 0, // first terminal in zone
    "CommandNumber": 6, // custom command number
    "CommandEnum": 22, // <- ReactorStartup command 
    "DeleteCommand": true
  }
}
```
\
UnhideTerminalCommand
```
{
  "Type": 10026, // or "UnhideTerminalCommand"
  "LocalIndex": 0,
  "Dimension": 0,
  "Layer": 0,
  "UnhideTerminalCommand": {
    "TerminalIndex": 0, // first terminal in zone
    "CommandNumber": 6, // custom command number
    "CommandEnum": 22 // <- ReactorStartup command
  }
}
```
\
AddChainPuzzleToSecurityDoor 
```
// May be incompatible with ExtraChainedPuzzleCustomization!
{
  "Type": 10027, // "AddChainPuzzleToSecurityDoor",
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 1,
  "WardenIntel": "door is rigged noob",
  "ChainPuzzle": 139
}
```

## Amor's Events
NestedEvent
```
// Useful for multi-conditioned events, or checking a condition after a delay
{
  "Type": 20000, // "NestedEvent" 
  "NestedEvent": {
    "EventsToActivate": [] // list of events
  }
}
```
```
{
  "Type": 20000,
  "NestedEvent": {
    "Type": "RandomAny", // Accepted enums: ActivateAll, RandomAny. Default is ActivateAll!
    "MaxRandomEvents": 1, // Number of events in EventsToActivate to randomly select
    "AllowRepeatsInRandom": false, // Allow events to be rerolled when randomly selecting
    "EventsToActivate": []
  }
}
```
\
StartEventLoop
```
{
  "Type": 20001, // "StartEventLoop"
  "StartEventLoop": {
    "LoopIndex": 0,
    "LoopDelay": 1.0, // time between loops. can't be less than 1.0 second
    "LoopCount": -1, // amount of loops. -1 = infinite
    "EventsToActivate": []
  }
}
```
```
{
  "Type": 20001,
  "EventLoop": { // can use either StartEventLoop or EventLoop!
    "LoopIndex": 0,
    "LoopDelay": 1.0,
    "LoopCount": -1,
    "EventsToActivate": []
  }
}
```
\
StopEventLoop
```
{
  "Type": 20002, // "StopEventLoop"
  "Count": 0 // stop specified index. -1 stops all event loops
}
```
\
TeleportPlayer
```
{
  "Type": 20003, // "TeleportPlayer"
  "DimensionIndex": 0, // REQUIRED! if using multiple dims, you must have multiple events
  "Duration": 0.0,
  "TeleportPlayer": { // should automatically play the warp sound event
    "PlayerFilter": [], // list of players to TP. accepted values: [0, 1, 2, 3]
    "PlayWarpAnimation": true,
    "FlashTeleport": false, // TP players back to their original positions
    "WarpSentries": true,
    "WarpBigPickups": true,
    /* will warp BPUs if they are dropped on ground, and # of players teleporting = lobby size. 
    randomly picks a player to send each BPU to. won't warp anything if FlashTeleport is true. */
    "SendBPUsToHost": false, // send all BPUs to host, instead
    "Player0Position": {
      "x": 0,
      "y": 0,
      "z": 0
    },
    "Player0LookDir": 0, // 0 forward, 1 left, 2 right, 3 backward, 4 retain current look direction
    "Player1Position": {
      "x": 0,
      "y": 0,
      "z": 0
    },
    "Player1LookDir": 0,
    "Player2Position": {
      "x": 0,
      "y": 0,
      "z": 0
    },
    "Player2LookDir": 0,
    "Player3Position": {
      "x": 0,
      "y": 0,
      "z": 0
    },
    "Player3LookDir": 0
  }
}
```
\
InfectPlayer
```
{
  "Type": 20004, // "InfectPlayer"
  "LocalIndex": 0,
  "Duration": 0.0,
  "InfectPlayer": {
    "PlayerFilter": [0, 1, 2, 3],
    "InfectionAmount": 0.0, // can be positive or negative!
    // value between 0-100. internally divided by 100 (as pInfection is a percentage). adds to current infection level (for now)
    "InfectOverTime": false,
    "UseZone": false
  }
}
```
DamagePlayer
```
{
  "Type": 20005, // "DamagePlayer"
  "LocalIndex": 0,
  "Duration": 0.0,
  "DamagePlayer": {
    "PlayerFilter": [0, 1, 2, 3],
    "DamageAmount": 0.0, // can be positive or negative!
    // value between 0-100. internally divided by 4 (as Health is actually 25). you can kill players with this
    "DamageOverTime": false,
    "UseZone": false
  }
}
```
\
RevivePlayer
```
{
  "Type": 20006, // "RevivePlayer"
  "RevivePlayer": {
    "PlayerFilter": [0, 1, 2, 3]
    // all players is default, so optional if you want to only revive certain players for some reason…?
  }
}
```
```
{
  "Type": 20006
}
```
\
AdjustAWOTimer
```
{
  "Type": 20007, // "AdjustAWOTimer"
  "Duration": 0.0 // can be positive or negative
}
```
```
{
  "Type": 20007,
  "AdjustTimer": {
    "Duration": 0.0, // can be nested in AdjustTimer or outside as seen above, but nested is prioritized
    "Speed": 0.0, // can be positive or negative
    "UpdateText": true, // Note you must include both CustomText and TimerColor, when true
    "CustomText": "[COUNTUP]°C / [CMAX] ~~ Cooling...",
    "TimerColor": "white"
  }
}
```
\
Countup
```
{
  "Type": 20008, // "Countup"
  "Duration": 3000.0,
  "Countup": {
    "StartValue": -100.0,
    "Speed": 10.0,
    "TimerText": "<u>Reactor Core Status</u>", // Accepts TextDB, too
    "CustomText": "[COUNTUP]°C / [CMAX] ~~ Good", // MUST include [COUNTUP] to add the counter element. [CMAX] is optional
    "TimerColor": "orange",
    "DecimalPoints": 2,
    "EventsOnProgress": [],
    "EventsOnDone": []
  }
}
```
```
"EventsOnProgress": [
  {
    "Progress": 0.5, // range from 0.0 - 1.0
    "Events": [] // events will only activate once!
  }
]
```
\
ForceCompleteChainPuzzle
```
{
  "Type": 20009, // "ForceCompleteChainPuzzle"
  "ChainPuzzle": 249,
  "Count": 0 // Force complete X number of scans, if not 0
}
```
\
SpawnNavMarker
```
{
  "Type": 20010, // "SpawnNavMarker"
  "Count": 0, // Required, index of NavMarker
  "Enabled": true, // show/hide
  "Position": {
    "x": 0,
    "y": 0,
    "z": 0
  },
  "SpecialText": 0 // Optional, use a valid WorldEventObjectFilter's position instead
}
```
\
ShakeScreen
```
{
  "Type": 20011, // "ShakeScreen"
  "Duration": 7.0,
  "CameraShake": { // ymmv
    "Radius": 100.0,
    "Amplitude": 0.9,
    "Frequency": 120.0,
    "Directional": true
  }
}
```
\
StartPortalMachine
```
{
  "Type": 20012, // "StartPortalMachine"
  "Layer": 0,
  "DimensionIndex": 0,
  "LocalIndex": 0,
  "Enabled": true, // If false, don't auto start portal
  "Portal": {
    "TargetDimension": 1,
    "TargetZone": 0
  }
}
```
\
SetSuccessScreen
```
{
  "Type": 20013, // "SetSuccessScreen"
  "Duration": 0.0,
  "SuccessScreen": {
    "Type": "SetSuccessScreen", // Accepted values: SetSuccessScreen, FlashFakeScreen **(i don't recommend this, you can return to lobby if the button is clicked lol)**
    "CustomSuccessScreen": 0, // Accepts: 0 = Default, 1 = Resources Expended, 2 = Signal Lost, 3 = Stack Empty, or a prefab path to a custom screen
    "FakeEndScreen": "CMP_EXPEDITION_SUCCESS", // Accepts: CMP_EXPEDITION_SUCCESS, CMP_EXPEDITION_FAIL 
  }
}
```
\
PlaySubtitles
```
{
  "Type": 20014, // "PlaySubtitles"
  "Duration": 6.0,
  "SoundSubtitle": "[???]\nWhy are you still here?" // Accepts string or TextID
}
```
\
MultiProgression
```
{
  "Type": 20015, // "MultiProgression"
  "MultiProgression": [ // List of progressions, so can have as many as desired!
    {
      "CustomSubObjectiveHeader": "Go to [ZONE_1]", // Accepts string or TextID
      "CustomSubObjective": "Portal is there btw", // Set to 0 on both to clear
      "Index": 0, // Required
      "OverrideTag": 0 // Change the tag text in [PROGRESSION]
    }
  ]
}
```
\
PlayWaveRoarSound
```
{
  "Type": 20016, // "PlayWaveRoarSound"
  "WaveRoarSound": {
    "RoarSound": "Pouncer", // Accepted enums: Striker, Shooter, Birther, Shadow, Tank, Flyer, Immortal, Bullrush, Pouncer, Striker_Berserk, Shooter_Spread
    "RoarSize": "Big", // Accepted enums: Small, Medium, Big
    "IsOutside": false
  },
  "Position": {
    "x": 0,
    "y": 0,
    "z": 0
  },
  "SpecialText": 0 // Optional, use a valid WorldEventObjectFilter's position instead
}
```
\
CustomHudText
```
{
  "Type": 20017, // "CustomHudText"
  "Enabled": true,
  "CustomHudText": {
    "Title": 0, // Accepts string or TextID
    "Body": 0
  }
}
```
SpecialHudTimer
```
// Note that starting a new SpecialHudTimer will not terminate the previous one!
{
  "Type": 20018, // "SpecialHudTimer"
  "Duration": 10.0,
  "SpecialHudTimer": {
    "Message": "Time Until Over: [TIMER]\nPercent through: [PERCENT]", // Optionally can include [TIMER] or [PERCENT] to show in text
    "Style": "Default", // Changes the color/flashing of the text and progress bar. Accepted enums: Default, Message, Bioscan, Warning, BioscanAlarm
    "Priority": -2, // Reactor (-1), ChainPuzzles + Downed msg (0), and Uplinks (10) share this hud. Highest priority will be displayed
    "ShowTimeInProgressBar": true,
    "EventsOnProgress": [],
    "EventsOnDone": []
  }
}
```
```
"EventsOnProgress": [
  {
    "Progress": 0.5, // range from 0.0 - 1.0
    "Events": [] // events will only activate once!
  }
]
```