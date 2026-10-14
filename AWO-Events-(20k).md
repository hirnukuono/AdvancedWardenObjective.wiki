# Amor's Events
## NestedEvent
Extremely useful for organization, multi-conditioned events, and checking a condition (for vanilla events) after a delay.\
Execute all events without any randomization. Either format is accepted.
```jsonc
{
  "Type": 20000, // NestedEvent
  "Events": []
}
```
```jsonc
{
  "Type": 20000, // NestedEvent
  "NestedEvent": {
    "Type": "ActivateAll",
    "PlayerFilter": [],
    "EventsToActivate": []
  }
}
```

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Type**\
Change nested event mode.
- Type: NestedMode (enum: byte)
- Default: "ActivateAll"
- Accepted Values:
  - ActivateAll: Activate all events, no randomization.
  - RandomAny: Randomly select events.
  - RandomWeighted: Randomly select weighted groups of events.

**PlayerFilter**\
Restricts the NestedEvent to execute only when the number of players is above a minimum value or within a range. If set to a single value, there must be at least that many players in the lobby for the event to run. If set to a range of two values (`[min, max]`), there must be at least as many players as the first value and no more players than the second value.
- Type: Arrayable[int]
- Default: 0

**EventsToActivate**\
List of events to execute.
- Type: List[WardenObjectiveEventData]

</details>
<br>

Somewhat redundant now in favor of the wheel.\
Randomly execute events in a uniform fashion: each event has an equal chance of being selected. 
```jsonc
{
  "Type": 20000, // NestedEvent
  "NestedEvent": {
    "Type": "RandomAny", 
    "MaxRandomEvents": 1,
    "AllowRepeatsInRandom": false,
    "PlayerFilter": [],
    "EventsToActivate": []
  }
}
```
Note that all events here are eligible to be randomly selected. So if you're looking to randomly execute a list or group of events, see the RandomWeighted mode. 
<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Type**\
Change nested event mode.
- Type: NestedMode (enum: byte)
- Default: "ActivateAll"
- Accepted Values:
  - ActivateAll: Activate all events, no randomization.
  - RandomAny: Randomly select events.
  - RandomWeighted: Randomly select weighted groups of events.

**MaxRandomEvents**\
Number of events to randomly select. The lower value of total events or MaxRandomEvents will be what's used.
- Type: int
- Default: -1

**AllowRepeatsInRandom**\
Allow events to be rerolled after being selected.
- Type: bool
- Default false

**PlayerFilter**\
Restricts the NestedEvent to execute only when the number of players is above a minimum value or within a range. If set to a single value, there must be at least that many players in the lobby for the event to run. If set to a range of two values (`[min, max]`), there must be at least as many players as the first value and no more players than the second value.
- Type: Arrayable[int]
- Default: 0

**EventsToActivate**\
List of events to randomly execute.
- Type: List[WardenObjectiveEventData]

</details>
<br>

Randomly execute groups of events in a weighted fashion. It's easier to visualize this as spinning a gameshow wheel.\
(This mode is complex.)
```jsonc
{
  "Type": 20000, // NestedEvent
  "NestedEvent": {
    "Type": "RandomWeighted",
    "MaxRandomEvents": 1, 
    "AllowRepeatsInRandom": false,
    "PlayerFilter": [],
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

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Type**\
Change nested event mode.
- Type: NestedMode (enum: byte)
- Default: "ActivateAll"
- Accepted Values:
  - ActivateAll: Activate all events, no randomization.
  - RandomAny: Randomly select events.
  - RandomWeighted: Randomly select weighted groups of events.

**MaxRandomEvents**\
Amount of times to spin the wheel.
- Type: int
- Default: -1

**AllowRepeatsInRandom**\
If false, remove groups from the wheel after selection. (See RepeatCount and IsInfinite, otherwise.)
- Type: bool
- Default false

**PlayerFilter**\
Restricts the NestedEvent to execute only when the number of players is above a minimum value or within a range. If set to a single value, there must be at least that many players in the lobby for the event to run. If set to a range of two values (`[min, max]`), there must be at least as many players as the first value and no more players than the second value.
- Type: Arrayable[int]
- Default: 0

**EventsToActivate**\
Events here can still be executed! Events with Trigger 0/1 (None/OnStart) will run first before any wheel spins, 2 (OnMid) after each wheel spin, and 3 (OnEnd) after wheel is done spinning.
- Type: List[WardenObjectiveEventData]

**WheelOfEvents**\
Weighted groups of events to be randomly selected. The total weight is cummulative.
Type: List[EventsOnRandomWeight]

<details>
  <summary>EventsOnRandomWeight</summary>
<br>

**DebugName**\
Purely for debugging purposes. Enable Verbose logging in config for more info.
- Type: string

**Weight**\
Can be any positive number, does not have to be from 0.0 to 1.0. Total weight is cummulative.\
From top to bottom, the first group with a weight less than the value rolled will be selected.
For example: You have four groups with weights of [50, 50, 25, 25] for a total weight of 150. Groups 1 & 2 would have a weight of 50/150 (1/3), and Groups 3 & 4 would have a weight of 25/150 (1/6).
- Type: float

**RepeatCount**\
Number of times a group can be selected if both AllowRepeatsInRandom and IsInfinite are false. Each group can be selected at least once.\
Count starts at 1.
- Type: int

**IsInfinite**\
If both AllowRepeatsInRandom and IsInfinite are true, then the group can be rerolled indefinitely. 
- Type: bool

</details>
</details>

## StartEventLoop
An easy way to repeatedly execute warden events.
```jsonc
{
  "Type": 20001, // StartEventLoop
  "EventLoop": {
    "LoopIndex": 0,
    "LoopDelay": 1.0,
    "LoopCount": -1,
    "EventsToActivate": []
  }
}
```

<details>
  <summary><b>Fields (expand)</b></summary>

Restoring from a checkpoint or host migration will terminate EventLoops. Late-join players, as of the current version, won't be able  execute clientside events.

**EventLoop**
- Alt. Name: `StartEventLoop`

**LoopIndex**\
REQUIRED! Index used to keep track of active event loops.
- Type: int
- Default: 0

**LoopDelay**\
Delay between each event loop. Cannot be less than 1 second!
- Type: float
- Default: 1.0

**LoopCount**\
If -1, repeat event loop infinitely. Otherwise, repeat event loop X times.
- Type: int
- Default: -1

</details>

## StopEventLoop
An event to stop an active event loop.
```jsonc
{
  "Type": 20002, // StopEventLoop
  "Count": 0
}
```

**Count**\
Stop the specified EventLoop index. If -1, stop all event loops.
- Type: int
- Default: 0

## TeleportPlayer
A more customizable event used to warp players.\
Note that this event has two different versions but both should be compatible.

<details>
  <summary><b>New (expand)</b></summary>
<br>

This version enables more than four player warps, multiple dimensions in one event, individual flash durations, and allows world event objects to be used.
```jsonc
{
  "Type": 20003, // TeleportPlayer
  "DimensionIndex": 0,
  "Duration": 0.0,
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "WorldEventObjectFilter": "",
  "TeleportPlayer": {
    "FlashTeleport": false,
    "WarpSentries": true,
    "WarpBigPickups": true,
    "SendBigPickupsToHost": false,
    "FullTeamOverflow": false,
    "FromLocation": {
        "Enabled": false,
        "DimensionIndex": 0,
        "Layer": 0,
        "LocalIndex": 0
    },
    "TPData": [
      {
        "PlayerIndex": 0,
        "DimensionIndex": 0,
        "Position": {
          "x": 0.0,
          "y": 0.0,
          "z": 0.0
        },
        "WorldEventObjectFilter": "",
        "LookDirection": 0, // 0 forward, 1 left, 2 right, 3 backward, 4 retain current look direction
        "LookDirectionV3": {
          "x": 0.0,
          "y": 0.0,
          "z": 0.0
        },
        "PlayWarpAnimation": false,
        "FlashDuration": 0.0
      }
    ]
  }
}
```
**DimensionIndex**\
The general DimensionIndex field will be used if the nested field(s) are 0.
- Fallback: `TPData`-nested (priority). General field (accepted).
- Type: eDimensionIndex (enum)

**Duration/FlashDuration**\
The general Duration field will be used if FlashTeleport is true and the nested field(s) are 0. 
- Fallback: `TPData`-nested (priority). General field (accepted).
- Type: float

**Position**\
The general Position field will be used if the nested field(s) are 0.
- Fallback: `TPData`-nested (priority). General field (accepted).
- Type: Vector3

**WorldEventObjectFilter**\
The general WorldEventObjectFilter field will be used if Position and the nested field are 0.
- Alt. Name: SpecialText (only for the general field)
- Fallback: `TPData`-nested (priority). General field (accepted).
- Position Fallback: Position
  - If Position is zero and WorldEventObjectFilter is not empty, exists, and is enabled, then use the position of the world event object instead.
- Type: string

**FlashTeleport**\
Warp players back to their original dimension and position. Note that this applies to all players listed in TPData.
- Type: bool
- Default: false

**WarpSentries**\
Toggle warping sentries. Note that this will apply to all players listed in TPData with sentries.
- Type: bool
- Default: true

**WarpBigPickups**\
Toggle warping big pickup items. Big pickups being held will warp with the player holding it. Otherwise, each item is sent to a random player. To prevent potential softlocks, big pickup items will only be warped under the following conditions:\
FlashTeleport is false, all active players in the lobby are being warped, the item was been picked up and has been placed on the ground, and the item is capable of being warped to other dimensions. 
- Type: bool
- Default: true

**SendBigPickupsToHost**\
Send all big pickups to the host instead. The same conditions for WarpBigPickups are required.
- Alt. Name: SendBPUsToHost
- Type: bool
- Default: false

**FullTeamOverflow**\
Useful if you're using TeleportPlayer for a full warp but want to support extended players from [LobbyExpansion](https://thunderstore.io/c/gtfo/p/Cactus/LobbyExpansion/). Only works if the number of players in the lobby is at least five, there are four TeleportDatas, and there are no TeleportDatas for extended player indices.
- Type: bool
- Default: false

**FromLocation**\
If enabled, only teleports players found in the specified zone(s). TPData's PlayerIndex is changed to be the Xth player in the specified zone(s), in lobby join order.
- Type: FromLocationData

**Enabled**\
Whether to enable or disable the FromLocation filter.
- Type: bool
- Default: false

**DimensionIndex/Layer/LocalIndex**\
Which global index(s) FromLocation will search. Can be lists to search multiple zones.
- Type: Arrayable[eDimensionIndex/LG_LayerType/eLocalZoneIndex] (enums)
- Default: Reality/MainLayer/Zone_0 (0/0/0)

**TPData**\
List of warp data for specific players. Can be greater than 4.
- Type: List[TeleportData]

**PlayerIndex**\
The Xth player to join the lobby. Starts at 0.
- Type: PlayerIndex (enum: byte)
- Default: 0

**LookDirection**\
The rotation of the player camera upon warping.
- Type: int
- Default: 0
- Accepted Values:
  - 0: North/Forward
  - 1: West/Left
  - 2: East/Right
  - 3: South/Backward
  - 4: Retain current look direction

**LookDirectionV3**\
Use if for specific non-cardinal camera angle for the player camera upon warping. Preferred over LookDirection if not 0.
- Fallback: LookDirectionV3 (priority). LookDirection (preferred).
- Type: Vector3
- Default: (0, 0, 0)

**PlayWarpAnimation**\
Show the warping animation.
- Type: bool
- Default: true

</details>

<details>
  <summary><b>Old (expand)</b></summary>
<br>

The old version now will be converted into the new format internally.\
Note that in the old version, the general DimensionIndex field is required. If warping to multiple dimensions you will need multiple TeleportPlayer events.

```jsonc
{
  "Type": 20003, // TeleportPlayer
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
    "P0LookDir": 0, // 0 forward, 1 left, 2 right, 3 backward, 4 retain current look direction
    "Player1Position": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "P1LookDir": 0,
    "Player2Position": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "P2LookDir": 0,
    "Player3Position": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "P3LookDir": 0
  }
}
```
Many of the fields here are identical to the new version, so they will be omitted to save space.

**DimensionIndex**\
REQUIRED! If teleporting players to multiple dimensions, you'll have to have multiple TeleportPlayer events.
- Type: eDimensionIndex (enum)
- Default: 0

**PlayerFilter**\
List of players to TP. Gets the Xth player to join the lobby to warp.
- Type: HashSet[PlayerIndex]
- Default: (empty)

**PlayerXPosition**\
Position to warp player to. Note that you do not have to use all four PlayerXPosition fields.
- Type: Vector3
- Default: (0, 0, 0)

**PXLookDir**\
Look direction for the warped player. Note that you do not have to use all four PXLookDir fields.
- Type: int
- Default: 0
- Accepted Values:
  - 0: North/Forward
  - 1: West/Left
  - 2: East/Right
  - 3: South/Backward
  - 4: Retain current look direction

</details>

## InfectPlayer
An event to give or take infection for players.
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 20004, // InfectPlayer
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Duration": 0.0,
  "InfectPlayer": {
    "PlayerFilter": [0, 1, 2, 3],
    "FullTeamOverflow": true,
    "InfectionAmount": 0.0,
    "InfectOverTime": false,
    "Interval": 1.0,
    "UseZone": false
  }
}
```

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**PlayerFilter**\
List of players give infection to. Gets the Xth player to join the lobby to give/take infection.
- Type: List[PlayerIndex]
- Default: [0, 1, 2, 3]

**FullTeamOverflow**\
Useful if you're using InfectPlayer and want to support extended players from [LobbyExpansion](https://thunderstore.io/c/gtfo/p/Cactus/LobbyExpansion/). Only works if the number of players in the lobby is at least five and the first four players are PlayerFilter.
- Type: bool
- Default: true

**InfectionAmount**\
Adds to or subtracts from the player's current infection level. Value between positive/negative 0 to 100. Is internally divided by 100 (as pInfection is a percentage). 
- Type: float
- Default: 0.0

**InfectOverTime**\
Toggle applying a fraction of InfectionAmount per Interval.
- Type: bool
- Default: false

**Interval**\
Time between each infection tick.
- Type: float
- Default: 1.0

**UseZone**
Apply infection only if players are in the specified zone.
- Type: bool
- Default: false

</details>

## DamagePlayer
An event to apply positive or negative damage to a player.
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 20005, // DamagePlayer
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Duration": 0.0,
  "DamagePlayer": {
    "PlayerFilter": [0, 1, 2, 3],
    "FullTeamOverflow": true,
    "DamageAmount": 0.0,
    "DealPercentageDamage": false,
    "DamageOverTime": false,
    "Interval": 1.0,
    "UseZone": false
  }
}
```

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**PlayerFilter**\
List of players give damage to. Gets the Xth player to join the lobby to give/take infection.
- Type: List[PlayerIndex]
- Default: [0, 1, 2, 3]

**FullTeamOverflow**\
Useful if you're using DamagePlayer and want to support extended players from [LobbyExpansion](https://thunderstore.io/c/gtfo/p/Cactus/LobbyExpansion/). Only works if the number of players in the lobby is at least five and the first four players are PlayerFilter.
- Type: bool
- Default: true

**DamageAmount**\
You can kill and heal players with this. Value between positive/negative 0 to 100. Is internally divided by 4 (as Health is actually 25). 
- Type: float
- Default: 0.0

**DealPercentageDamage**\
Switches the internal damage divisior from ``playerData.health`` to ``Damage.healthMax``. Useful for rundowns which change the value of player health.
- Type: bool
- Default: false

**DamageOverTime**\
Toggle applying a fraction of DamageAmount per Interval.
- Type: bool
- Default: false

**Interval**\
Time between each damage tick.
- Type: float
- Default: 1.0

**UseZone**\
Apply damage only if players are in the specified zone.
- Type: bool
- Default: false

</details>

## RevivePlayer
An event to revive downed players.
```jsonc
{
  "Type": 20006 // RevivePlayer
}
```
```jsonc
{
  "Type": 20006, // RevivePlayer
  "RevivePlayer": {
    "PlayerFilter": [0, 1, 2, 3],
    "FullTeamOverflow": true,
  }
}
```
**PlayerFilter**\
List of players to revive. Default is full lobby (four); if you want to revive specific players for some reason?
- Type: List[PlayerIndex]
- Default: [0, 1, 2, 3]

**FullTeamOverflow**\
Useful if you're using RevivePlayer and want to support extended players from [LobbyExpansion](https://thunderstore.io/c/gtfo/p/Cactus/LobbyExpansion/). Only works if the number of players in the lobby is at least five and the first four players are PlayerFilter.
- Type: bool
- Default: true

## AdjustAWOTimer
An event to modify AWO's [Countdown](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#countdown) or [Countup](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#countup).
```jsonc
{
  "Type": 20007, // AdjustAWOTimer
  "Duration": 0.0
}
```
```jsonc
{
  "Type": 20007, // AdjustAWOTimer
  "AdjustTimer": {
    "Duration": 0.0,
    "Speed": 0.0,
    "UpdateTitleText": false,
    "TitleText": 0,
    "UpdateBodyText": false,
    "BodyText": 0,
    "UpdateColor": false,
    "TimerColor": "red",
    "UpdateSpecialHud": false,
    "SpecialHudIndex": 0,
    "SpecialHudTimeModifier": 0.0
  }
}
```

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Duration**\
Time/Amount to modify by. Does nothing for Duration if 0.\
For Countdown a positive value *increases* the time remaining. For Countup a positive value *adds* to the counter.
- Fallback: `AdjustTimer`-nested (priority). General field (accepted).
- Type: float

**Speed**\
Only works for Countup! Can be positive or negative. Normal speed is 1.0.
- Type: float
- Default: 1.0

**UpdateTitleText**\
Toggle to change the title/header text.
- Type: bool
- Default: false

**TitleText**\
Change the title/header text here. Can be empty.
- Type: LocaleText

**UpdateBodyText**\
Only works for Countup! Toggle to change the body text.
- Alt. Name: CustomText
- Type: bool
- Default: false

**BodyText**\
Only works for Countup! Change the body text.
- Alt. Name: CustomText
- Type: LocaleText

**UpdateColor**\
Toggle to change the color.\
Note that there is an arbitrary backwards compatibility quirk where UpdateColor will override to true if UpdateBodyText is true and BodyText is not empty.
- Type: bool
- Default: false

**TimerColor**\
Change the color of the timer/counter.
- Type: Color
- Default: "red"

**UpdateSpecialHud**\
If there is an active, timed, indexed SpecialHud (StartIndexTimer), toggle to change its time.
- Type: bool
- Default: false

**SpecialHudIndex**\
Index of the SpecialHud.
- Type: int

**SpecialHudTimeModifier**\
Time/Amount to modify the SpecialHud by. A positive value increases the time remaining. For InvertProgress true, a negative value increases the time remaining.
- Type: float

</details>

## Countup
If you're familiar with [Lockout 2 E1's heat gimmick](https://youtu.be/IQWBdBxx390?si=lHDHaFhikoHGH3sU), this event is similar to that! Essentially, this is a time-based counter using the same vanilla survival timer hud. Some math is required.
```jsonc
{
  "Type": 20008, // Countup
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
```jsonc
"EventsOnProgress": [
  {
    "Progress": 0.0,  // clamped range from 0.0 - 1.0
    "Events": []      
  }
]
```
Note if using this event in "EventsOnElevatorLand", add a small delay.\
Starting a new [Countdown](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#countdown), [Countup](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#countup), or [CustomHudText](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#customhudtext) will terminate the previous one and will not execute anymore of its events. Restoring from a checkpoint or host migration will terminate Countup. Late-join players, as of the current version, won't be able to see the counter or execute clientside events.

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

Example: With a StartValue of 0.0, Speed of 1.0, and Duration of 10.0, the counter will increment by 1.0/second for 10 seconds.

**Duration**\ 
Final value of the counter.
- Fallback: General field (preferred). `Countup`-nested (priority). 
- Type: float

**StartValue**\
The initial value of the counter. Can be negative, but cannot be greater than Duration.
- Type: float
- Default: 0.0

**Speed**\
The speed of the counter (1.0 speed = 1.0 second). Positive speed increments the counter, negative speed decrements the counter.
- Type: float
- Default: 1.0

**TitleText**\
Custom text for the title/header. Can be empty.
- Alt. Name: TimerText
- Type: LocaleText

**BodyText**\
MUST include `[COUNTUP]` somewhere in BodyText to add the counter element! `[CMAX]` is optional and shows the Duration.
- Alt. Name: CustomText
- Type: LocaleText

**TimerColor**\
Accepts most HTML colors or hex values.
- Type: Color
- Default: "red"

**DecimalPoints**\
Number of decimal points to show in `[COUNTUP]`.
- Type: int
- Default: 0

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
Events executed on counter completing.
- Type: List[WardenObjectiveEventData]

</details>

## ForceCompleteChainPuzzle
An event to force complete chained puzzles. [ExtraChainedPuzzleCustomization](https://thunderstore.io/c/gtfo/p/Inas07/ExtraChainedPuzzleCustomization/) bioscan events are supported.
```jsonc
{
  "Type": 20009, // ForceCompleteChainPuzzle
  "ChainPuzzle": 0,
  "Count": 0,
  "SpecialNumber": -1
}
```
Note that this event only completes the first active, matching chained puzzle (FIFO). For example, if two chained puzzles with ID 4 are active, then the first scan that was activated will be the one that is completed. 

**Count**\
The number of scans to complete, if not 0.
- Type: int
- Default: 0

**SpecialNumber**\
Use this field instead of ChainPuzzle when being used in a terminal command. Both fields cannot be used at the same time.
- Type: int
- Default: -1

## SpawnNavMarker
An event to spawn nav markers such as the purple ones used in R8.
- AllowArrayableGlobalIndex
- Arrayable[WEE_NavMarkerData]
```jsonc
{
  "Type": 20010, // SpawnNavMarker
  "Duration": 0.0,
  "Enabled": true, 
  "NavMarker": {
    "Index": 0,
    "Style": 10,
    "Title": 0,
    "Color": "#B36FF6", 
    "UsePin": true
  },
  "Position": {
    "x": 0,
    "y": 0,
    "z": 0
  },
  "WorldEventObjectFilter": ""
}
```
Hiding a nav marker.
```jsonc
{
  "Type": 20010, // SpawnNavMarker
  "Count": 0, 
  "Enabled": false
}
```

<details>
  <summary><b>Fields (expand)</b></summary>

as of the current version, nav markers persist through checkpoints and host migration. Late-join players won't be able to see older nav markers.

**Duration**\
If not 0, then destroy the nav marker after Duration (similiar to a terminal ping). You may reference the same index again after Duration to spawn a new nav marker.
- Type: float
- Default: 0.0

**Count/Index**\
REQUIRED! Used to keep track of AWO nav markers.\
Formerly used by the general *Count* field, which has priority unlike most other fallbacks. 
- Fallback: `NavMarker`-nested (preferred). General *Count* field (priority).
- Type: int

**Enabled**\
Hide or unhide the nav marker.
- Type: bool
- Default: true

**WorldEventObjectFilter**
- Alt. Name: SpecialText
- Position Fallback: Position
  - If Position is zero and WorldEventObjectFilter is not empty, exists, and is enabled, then use the position of the world event object instead.
- Type: string

**Style**\
The type of nav marker to spawn. There are a *lot* of styles.
- Type: NavMarkerOption (enum: ulong)
- Default: 10 (Waypoint | Distance)

<details>
  <summary>Accepted Values (expand)</summary>

Note: NavMarkerOption is a [flag enum](https://learn.microsoft.com/en-us/dotnet/fundamentals/runtime-libraries/system-flagsattribute) which is used to represent a boolean value, or combination of boolean values, as a single integer. Each boolean value has its own unique integer. As an easy example if you wanted to set a flag describing a food using the following values:
```
1 - Hot
2 - Cold
4 - Spicy
8 - Sour
16 - Sweet
32 - Bitter
64 - Salty
```
You'd set the flag to be the combination of the values you want to be true. For example if a food was cold and sweet, the required values would be 2 + 16 which gives 18. If it were the inverse and you needed to set every other condition to be true, you would instead add 1 + 4 + 8 + 32 + 64 and set the flag as 109. 

The default value for the Style field in the event is 2 + 8 which gives 10, combining the waypoint and distance styles. If you need only one style (example: "CautionDistance") then you may use the string name instead of the integer, same as normal enums. Make sure the value isn’t larger than a 64 bit integer. You should also be able to use hex.
```
Empty = 0
Player = 1
Waypoint = 2
EdgeArrow = 4
Distance = 8
Title = 16
Selection = 32
Ping = 64
Enemy = 128
DroneDiscovery = 256
LookAt = 512
Ammo = 1024
Health = 2048
Loot = 4096
Terminal = 8192
Caution = 16384
HSU = 32768
Door = 65536
PlayerInCompass = 131072
Sign = 262144
ResourceLocker = 524288
ResourceBox = 1048576
Generator = 2097152
Disinfection = 4194304
CarryItem = 8388608
BulkheadMain = 16777216
BulkheadSecondary = 33554432
BulkheadThird = 67108864
Consumables = 134217728
ObjectivePickup = 268435456
ToolRefill = 536870912
SecurityDoor = 1073741824
BulkheadDoor = 2147483648
ApexDoor = 4294967296
BloodDoor = 8589934592
SecurityDoorCheckpoint = 17179869184
BulkheadDoorCheckpoint = 34359738368
ApexDoorCheckpoint = 68719476736
BloodDoorCheckpoint = 137438953472
BulkheadDC = 274877906944
PlayerTitle = 17
EdgeArrowTitle = 20
EdgeArrowTitlePing = 84
PlayerTitleDistance = 25
WaypointTitle = 18
WaypointTitleDistance = 26
WaypointTitleDistancePing = 90
WaypointPing = 66
SelectionTitleDistance = 56
LookatDistance = 520
LookatTitleDistance = 536
EnemyDistance = 136
EnemyTitleDistance = 152
AmmoDistance = 1032
AmmoTitleDistance = 1048
HealthDistance = 2056
HealthTitleDistance = 2072
LootDistance = 4104
LootTitleDistance = 4120
TerminalDistance = 8200
TerminalTitleDistance = 8216
CautionDistance = 16392
CautionTitleDistance = 16408
HSUDistance = 32776
HSUTitleDistance = 32792
DoorDistance = 65544
DoorTitleDistance = 65560
SignDistance = 262152
SignTitleDistance = 262168
ResourceLockerDistance = 524296
ResourceLockerTitleDistance = 524312
ResourceBoxDistance = 1048584
ResourceBoxTitleDistance = 1048600
GeneratorDistance = 2097160
GeneratorTitleDistance = 2097176
DisinfectionDistance = 4194312
DisinfectionTitleDistance = 4194328
CarryItemDistance = 8388616
CarryItemTitleDistance = 8388632
BulkheadMainTitleDistance = 16777240
BulkheadSecondaryTitleDistance = 33554456
BulkheadThirdTitleDistance = 67108888
ConsumableTitleDistance = 134217752
ObjectivePickupDistance = 268435480
ToolRefillDistance = 536870936
SecurityDoorDistance = 1073741848
BulkheadDoorDistance = 2147483672
ApexDoorDistance = 4294967320
BloodDoorDistance = 8589934616
SecurityDoorCheckpointDistance = 17179869208
BulkheadDoorCheckpointDistance = 34359738392
ApexDoorCheckpointDistance = 68719476760
BloodDoorCheckpointDistance = 137438953496
BulkheadDCDistance = 274877906968
```

</details>
<br>

**Title**\
Custom text in the nav marker. Only shown depending on the style.
- Type: LocaleText

**Color**\
Accepts most HTML colors or hex values. Default is the R8 purple WE nav marker color.\
The objective green color is `#60A226`. Woods is `#C21F4E`, Dauda is `#18935E`, Hackett is `#20558C`, Bishop is `#7A1A8E`.
- Type: Color
- Default: `#B36FF6`

**UsePin**\
Add a little white dot at the bottom of the nav marker.
- Type: bool
- Default: true

</details>

## ShakeScreen
An event to violently shake the screen, similiar to some R8 levels.
```jsonc
{
  "Type": 20011, // ShakeScreen
  "Duration": 0.0,
  "CameraShake": {
    "Radius": 0.0,
    "Amplitude": 0.0,
    "Frequency": 0.0,
    "Directional": true
  },
  "Position": {
    "x": 0,
    "y": 0,
    "z": 0
  },
  "WorldEventObjectFilter": ""
}
```

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Duration**\
How long to shake the screen for.
- Fallback: `CameraShake`-nested (priority). General field (preferred).
- Type: float

**Radius**
The distance from the local player position the camera will shake for.
- Type: float
- Default: 0.0

**Amplitude**\
How intense the shake will be. Note that the intensity is affected by the screen shake in-game setting.
- Type: float
- Default: 0.0

**Frequency**\
How often the shake will occur during the Duration.
- Type: float
- Default: 0.0

**Directional**\
Relates to the direction in which someone is situated (IDK).
- Type: bool
- Default: true

**WorldEventObjectFilter**\
- Alt. Name: SpecialText
- Position Fallback: Position
  - If Position is zero and WorldEventObjectFilter is not empty, exists, and is enabled, then use the position of the world event object instead.
- Type: string

</details>

## StartPortalMachine
An event to startup a portal machine without needing a MWP and change the target dimension.
```jsonc
{
  "Type": 20012, // StartPortalMachine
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
Note that this event only works for geomorphs that have the correct functional portal components. For the majority of portal tiles, this will be everything except the R8E2 portal. The portal chained puzzle cannot be changed via warden events.

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

Internally, after completing the portal scan two sets of events are executed: A DimensionWarpTeam event with a delay of 5 seconds to dimension 1, and any events in "EventsOnPortalWarp" (immediately).

**Enabled**\
If false, don't auto-start portal.
- Type: bool
- Default: true

**TargetDimension**\
By default, this is dimension 1.
- Type: eDimensionIndex (enum)
- Default: 1

**TeleportDelay**\
Change the delay for the internal Type 8.
- Type: float
- Default: 5.0

**PreventPortalWarpTeamEvent**\
If true, change the internal Type 8 to a Type 0 to do nothing. Use this field if you want more complex warping than the Type 8.

</details>

## SetSuccessScreen
An event for changing the success screen and/music mid-level.
```jsonc
{
  "Type": 20013, // CustomSuccessScreen
  "SpecialText": 0,
  "SuccessScreen": {
    "Type": "SetSuccessScreen",
    "CustomSuccessScreen": 0,
    "OverrideMusic": 0
  }
}
```
Changing the success screen text only.
```jsonc
{
  "Type": 20013, // CustomSuccessScreen
  "SpecialText": 0
}
```

<details>
  <summary><b>Fields (expand)</b></summary>

as of the current version, success screens are not synced for late-join players.

**SpecialText**\
Used for changing the success screen text.
- Type: LocaleText
- Default: 0

**Type**\
Event mode.
- Type: ScreenType (enum)
- AcceptedValues
  - SetSuccessScreeen
  - FlashFakeScreen

**OverrideMusic**\
Change the music at the success screen. Plays the default music if 0.
- Type: uint
- Default 0

**CustomSuccessScreen**\
Accepts: 0 = Default, 1 = Resources Expended, 2 = Signal Lost, 3 = Stack Empty, or a prefab path string to a custom screen!
- Type: WinScreen

<br>

For flashing a fake screen. It's super jank, and you can return everyone back to the lobby with it. Don't recommend using lol.
```jsonc
{
  "Type": 20013, // CustomSuccessScreen
  "Duration": 0.0,
  "SuccessScreen": {
    "Type": "FlashFakeScreen",
    "FakeEndScreen": "CMP_EXPEDITION_SUCCESS" 
  }
}
```
**FakeEndScreen**\
Notable end screens: CMP_EXPEDITION_SUCCESS, CMP_EXPEDITION_FAIL
- Type: eCM_MenuPage (enum)

<details>
  <summary>(Fuck around and find out)</summary>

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
</details>

## PlaySubtitles
Play and synchronize voice lines without needing a sound event!
```jsonc
{
  "Type": 20014, // PlaySubtitles
  "Duration": 4.0,
  "SoundSubtitle": 0
}
```
Displays subtitles two newlines at a time for the Duration.

**Duration**\
How long the subtitle is displayed for.
- Type: bool
- Default: 4.0 (in vanilla)

## MultiProgression
An epic alternative to the UpdateCustomSubObjective (Type 11) event!

<details>
  <summary>(Image)</summary>

![mps in my b4](https://github.com/user-attachments/assets/1997f657-e707-4ee3-8bcc-dd4a0767dc08)

</details>

Adding a new MP. Can define as many at one time as desired.
```jsonc
{
  "Type": 20015, // MultiProgression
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
  "Type": 20015, // MultiProgression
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
  "Type": 20015, // MultiProgression
  "MultiProgression": [
    {
      "CustomSubObjectiveHeader": 0,
      "CustomSubObjective": 0,
      "Index": 0
    }
  ]
}
```

<details>
  <summary><b>Fields (expand)</b></summary>

as of the current version, MPs persist through checkpoints and host migration. Late-join players won't be able to see older MPs.

**Layer**\
Set which layer to show the MP for when IsLayerIndependent is false. The general Layer field will be used if the nested field(s) are 0.
- Fallback: `MultiProgression`-nested (priority). General field (accepted).
- Type: LG_LayerType (enum: byte)

**MultiProgression**
- Type: List[WEE_SubObjectiveData]

**CustomSubObjectiveHeader**\
Same as vanilla.
- Type: LocaleText
- Default: 0

**CustomSubObjective**\
Same as vanilla.
- Type: LocaleText
- Default: 0

**Index**\
REQUIRED! Used to keep track of active MPs. Is internally incremented by 100 to not interfere with vanilla.
- Type: uint
- Default: 0

**Priority**\
Determines the order of elements in the lefthand side of the hud.\
Example: The primary objective and its help text is `int.MaxValue`, a progression objective is 0, and custom sub objective is `int.MinValue`.
- Type: int
- Default: 1

**IsLayerIndependent**\
If true, the MP will be visible in all layers. Otherwise, the MP will be visible until the local player exits from the specified layer.
- Type: bool
- Default: true

**OverrideTag**\
If 0, the tag will be PROGRESSION (localized). Otherwise it can be anything you fancy.\
For localization purposes, the TextDB IDs for the different layer tags are: PROGRESSION `2804195192`, MAIN `1729980802`, SECONDARY `3356421220`, OVERLOAD `192007757`.
- Type: LocaleText
- Default: 0

</details>

## PlayWaveRoarSound
Play any wave roar sound without spawning a wave.
```jsonc
{
  "Type": 20016, // PlayWaveRoarSound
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
}
```
*All* wave roars in the game are played from a single sound event (`PLAY_WAVE_DISTANT_ROAR`, `842263142`). Internally, the game applies [WWise switches](https://www.audiokinetic.com/en/public-library/2024.1.6_8842/?source=Help&id=working_with_switches_working_with_switches) depending on the roar type, roar size, and whether the current dimensions's DimensionDB's `IsOutside` is true.

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**RoarSound**\
The type of wave roar. Includes wave roars patched by [WaveRoarFix](https://thunderstore.io/c/gtfo/p/Amorously/WaveRoarFix/).
- Type: WaveRoarSound (enum: byte)
- Default: "Striker"
- Accepted Values:
  - Striker
  - Shooter
  - Birther
  - Shadow
  - Tank
  - Flyer
  - Immortal
  - Bullrush
  - Pouncer
  - Striker_Berserk
  - Shooter_Spread

**RoarSize**\
The size, intensity, or strength of the wave roar.
- Type: WaveRoarSize (enum: byte)
- Default: "Small"
- Accepted Values:
  - Small
  - Medium 
  - Big

**IsOutside**\
Applies an audio filter to the wave roar sound. In vanllia, this happens if the dimension is "Outside" (desert).
- Type: bool
- Default: false

**WorldEventObjectFilter**
- Alt. Name: SpecialText
- Position Fallback: Position
  - If Position is zero and WorldEventObjectFilter is not empty, exists, and is enabled, then use the position of the world event object instead.
- Type: string

</details>

## CustomHudText
Basically, the "disable error alarm on terminal" text on the hud, but customizable.
```jsonc
{
  "Type": 20017,
  "Enabled": true,
  "CustomHud": {
    "TitleText": 0,
    "BodyText": 0
  }
}
```
Note if using this event in "EventsOnElevatorLand", add a small delay.\
Starting a new [Countdown](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#countdown), [Countup](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#countup), or [CustomHudText](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#customhudtext) will terminate the previous one and will not execute anymore of its events. Restoring from a checkpoint or host migration will terminate CustomHudText. Late-join players, as of the current version, won't be able to see the custom hud text.

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**CustomHud**
- Alt. Name: CustomHudText

**Enabled**\
Show or hide the CustomHudText.
- Type: bool
- Default: true

**TitleText**\
The title/header text.
- Alt. Name: Title
- Type: LocaleText

**BodyText**\
The body text. Can be empty.
- Alt. Name: Body
- Type: LocaleText

</details>

## SpecialHudTimer
An event which lets you do special stuff in the hud. Basically, it's the part of the hud used for reactors, chained puzzles, and uplinks.
```jsonc
{
  "Type": 20018, // SpecialHudTimer
  "Duration": 10.0,
  "SpecialHud": {
    "Type": "StartTimer", // Accepted enums: StartTimer, StartIndexTimer, StartPersistent, StopIndex, StopAll
    "Index": 0,
    "Message": 0,
    "Style": "Default", // Accepted enums: Default, Message, Bioscan, Warning, BioscanAlarm
    "Priority": -2, 
    "ShowTimeInProgressBar": true,
    "InvertProgress": false,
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
If using this event in ""EventsOnElevatorLand"", add a small delay.\
*Note that unlike [Countdown](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#countdown), [Countup](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#countup), or [CustomHudText](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#customhudtext), starting a new SpecialHudTimer will `not` terminate the previous one.*\
Restoring from a checkpoint or host migration will terminate all SpecialHuds. Late-join players, as of the current version, won't be able to see the special hud or execute clientside events.

<details>
  <summary><b>Fields (expand)</b></summary>

Why have different modes? Because the original event only had the StartTimer mode.

**Duration**\
Duration the timed SpecialHud is active.
- Fallback: `SpecialHudTimer`-nested (priority). General field (preferred).
- Type: float

**SpecialHud**
- Alt. Name: SpecialHudTimer

**Type**\
The mode of the SpecialHud. Note that stopping an active, indexed SpecialHud will not execute anymore of its events.\
Unless someone asks for it, StopAll will not stop StartTimer'd SpecialHuds.
- Type: SpecialHudType (enum: byte)
- Default: "StartTimer"
- Accepted Values:
  - StartTimer: Start an unstoppable, timed SpecialHud.
  - StartIndexTimer: Start a timed, indexed SpecialHud (able to be stopped).
  - StartPersistent: Start a persistent SpecialHud.
  - StopIndex: Stop an active SpecialHud at Index X.
  - StopAll: Stop all active, indexed SpecialHuds.

**Index**\
Required for every mode except for StartTimer! This is for backwards compatibility, because the original event did not have different modes or allow for stopping SpecialHudTimers.
- Type: int
- Default: 0

**Message**\
The custom text for the SpecialHud. For timed SpecialHuds, you may optionally include `[TIMER]` or `[PERCENT]` to show the timer element or progress percent.
- Type: LocaleText

**Style**\
Changes the color and flashing text of Message and the progress bar.
- Type: ePUIMessageStyle (enum)
- Default: "Default"
- Accepted Values:
  - Default
  - Message
  - Bioscan
  - Warning
  - BioscanAlarm

**Priority**\
In vanilla, multiple "SpecialHuds" can be active at one time and are displayed based on the highest priority: Reactor `-1`, ChainedPuzzles & Downed msg `0`, and Uplinks `10`.
- Type: int
- Default: -2

**ShowTimeInProgressBar**\
For timed SpecialHuds, reflect the time remaining in the progress bar.
- Type: bool
- Default: true

**InvertProgress**\
For timed SpecialHuds, the time and progress are inverted!
- Type: bool
- Default: false

**EventsOnProgress**\
Only works for timed SpecialHuds! Execute events based on the progress of the Duration. Events will only execute once.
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
Only works for timed SpecialHuds! Events executed on timer completing.
- Type: List[WardenObjectiveEventData]

</details> 

## ForcePlayPlayerDialogue
An event to play player dialogue events regardless of the character or intensity state.
```jsonc
{
  "Type": 20019, // ForcePlayPlayerDialogue
  "Duration": 0.0,
  "DialogueID": 0,
  "PlayerDialogue": {
    "Type": "Closest", // Accepted enums: Closest, Specific, Random
    "CharacterID": 0,               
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

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Duration**\
If not 0, this changes the duration of dialgue subtitles the default of 4 seconds.
- Type: float
- Default: 0.0

**DialogueID**\
The ID of the PlayerDialogDataBlock to use.
- Type: uint
- Default: 0

**Type**\
The mode of ForcePlayerDialogue.
- Type: DialogueType (enum: byte)
- Default: "Closest"
- Accepted Values:
  - Closest: The character used will be the closest to the Position.
  - Specific: Use this specific character, if they have dialogue for the event.
  - Random: Use a random player in the lobby.

**CharacterID**\
An integer that corresponds to each character: Woods `0`, Dauda `1`, Hackett `2`, Bishop `3`. Does not support [LobbyExpansion](thunderstore.io/c/gtfo/p/Cactus/LobbyExpansion/).
- Type: int
- Default: 0

**IntensityState**\
Some voicelines will only play if the intensity state is X, whereas some change depending on the intensity state. You will have to look at the specific PlayerDialogDataBlock to determine this (good luck; have fun).
- Type: PlayerIntensityState (enum: byte)
- Default: "Exploration"
- Accepted Values:
  - Exploration: There are no hibernating enemies nearby.
  - Stealth: There are hibernates nearby.
  - Encounter: There are alerted enemies nearby.
  - Combat: Aggresive enemies have line of sight with the player.

**WorldEventObjectFilter**\
- Alt. Name: SpecialText
- Position Fallback: Position
  - If Position is zero and WorldEventObjectFilter is not empty, exists, and is enabled, then use the position of the world event object instead.
- Type: string

</details>

## SetTerminalLog
An event to add logs to a terminal. These logs can also execute events.
- AllowArrayableGlobalIndex
- Arrayable[WEE_SetTerminalLog]

Adding a log file.
```jsonc
{
  "Type": 20020, // SetTerminalLog
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "SetTerminalLog": {
    "TerminalIndex": 0,
    "Type": "Add", // Accepted enums: Add, Remove, Move        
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
Removing a log file
```jsonc
{
  "Type": 20020, // SetTerminalLog
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "SetTerminalLog": {
    "TerminalIndex": 0,
    "Type": "Remove", // Accepted enums: Add, Remove, Move
    "FileName": ""
  }
}
```
Moving a log file from one terminal to another.
```jsonc
{
  "Type": 20020, // SetTerminalLog
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "SetTerminalLog": {
    "TerminalIndex": 0,
    "Type": "Move", // Accepted enums: Add, Remove, Move
    "TargetDimensionIndex": 0,
    "TargetLayer": 0,
    "TargetLocalIndex": 0,
    "TargetTerminalIndex": 0,          
    "FileName": ""
  }
}
```

<details>
  <summary><b>Fields (expand)</b></summary>

Note: This event is untested if it is compatible with [LogLibrary](https://thunderstore.io/c/gtfo/p/JarheadHME/LogLibrary/).\
Note that as of the current version, logs added by this event persist through checkpoints and host migration. Late-join players will neither be able to see or read custom logs nor execute clientside events on read.

**SetTerminalLog**
- Alt. Name: TerminalLog

**TerminalIndex**\
Index of the terminal in the zone. Starts at 0.
- Type: int
- Default: 0

**Type**\
Mode of the SetTerminalLog event.
- Type: LogEventType (enum: byte)
- Default: "Add"
- Accepted Values:
  - Add: Add a new log to the terminal.
  - Remove: Remove a log from the terminal.
  - Move: Move a log from this terminal to another one.

**TargetDimensionIndex/TargetLayer/TargetLocalIndex**\
Global index of the target terminal. Can be in a different zone.

**TargetTerminalIndex**\
Index of the terminal target. Starts at 0.
- Type: int
- Default: 0

**FileName**\
REQUIRED! Same as vanilla: cannot already be present on the terminal and cannot be empty.
- Type: string

**FileContent**\
Required to add! Same as vanilla: cannot already be present on the terminal and cannot be empty.
- Type: LocaleText

**FileContentOriginalLanguage**\
Copy-pasted from vanilla. I believe this has to do with localization?
- Type: Language
- Default: 1
- Accepted Values:
  - English = 1
  - French
  - Italian
  - German
  - Spanish
  - Russian
  - Portuguese_Brazil
  - Polish
  - Japanese
  - Korean
  - Chinese_Traditional
  - Chinese_Simplified

**AttachedAudioFile**\
Copy-pasted from vanilla. Used for playing audio with the log file.
- Type: uint
- Default: 0

**AttachedAudioByteSize**\
Copy-pasted from vanilla. I believe this is just flavor text?
- Type: int
- Default: 0

**PlayerDialogToTriggerAfterAudio**\
Copy-pasted from vanilla. Used for triggering player dialogue after the audio (such as in R5).
- Type: uint
- Default: 0

**EventsOnFileRead**\
Warden events to execute after the log file is opened. Events will only execute once!
- Type: List[WardenObjectiveEventData]

</details>

## SetPocketItem
An event to add custom (fake) objective items to the hud.

<details>
  <summary>(Image)</summary>

![john fortnite](https://github.com/user-attachments/assets/306aa03a-ef12-4de3-8f69-2beb8461c6ce)

</details>

Add new PocketItems to the hud. Can define as many at one time as desired.
```jsonc
{
  "Type": 20021, // SetPocketItem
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
  ],
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "WorldEventObjectFilter": ""
}
```
Changing the count of an item: The code block below will change the count of index 0 to 2.
```jsonc
{
  "Type": 20021, // SetPocketItem
  "ObjectiveItems": [
    {
      "Index": 0,
      "Count": 2
    }
  ]
}
```
Removing an item: Set the count to 0 to remove it.
```jsonc
{
  "Type": 20021, // SetPocketItem
  "ObjectiveItems": [
    {
      "Index": 0,
      "Count": 0
    }
  ]
}
```

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Index**\
REQUIRED! Used to keep track of PocketItems.
- Type: int
- Default: 0

**Count**\
Sets the current count of the PocketItem. Does not increase/decrease the count.\
The general Count field will be used if the nested field(s) are 0.
- Fallback: `ObjectiveItem`-nested (preferred, priority). General field (accepeted).
- Type: int

**IsOnTop**\
Determines whether to add the PocketItem to the top or bottom of the objective items list.
- Type: bool
- Default: false

**TagType**\
Mode for how the owner of the PocketItem is determined. 
- PlayerTagType (enum: byte)
- Default: "Custom"
- Accepted Values:
  - Custom: Use the CustomTag field.
  - Specific: Use the PlayerIndex field. 
  - Random: Randomly select a player.
  - Closest: Pick the closest player to the Position.

**PlayerIndex**\
The name of the Xth player to join the lobby. Starts at 0. Note that if a PlayerIndex does not exist when the event executes, then nothing will happen.
- Type: PlayerIndex (enum: byte)
- Default: 0

**CustomTag**\
Field to use a custom name for the owner. Note that if CustomTag is empty, then nothing will happen when the event executes.
- Type: LocaleText

**WorldEventObjectFilter**\
Unless someone asks for it, there is no nested Position or WorldEventObjectFilter fields, so the general fields will apply to all PocketItems.
- Alt. Name: SpecialText
- Position Fallback: Position
  - If Position is zero and WorldEventObjectFilter is not empty, exists, and is enabled, then use the position of the world event object instead.
- Type: string

</details>

## DoInteractWeakDoorsInZone
An event to open or close all weakdoors in a zone depending on if Enabled is true.
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 20022, // DoInteractWeakDoorsInZone
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Enabled": true
}
```

## ToggleInteractWeakDoorsInZone
An event to apply an effect similiar to [SetBlackoutEnabled](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#setblackoutenabled), but only for all weakdoors in a zone if Enabled is true. 
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 20023, // ToggleInteractWeakDoorsInZone
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Enabled": true
}
```

## PickupSentries
An event to pickup all placed sentry guns.
```jsonc
{
  "Type": 20024 // PickupSentries
}
```

## SetOutsideDimensionData
A big event to dynamically change the outside dimension settings, such as the sun position and intensity. You could use this event to create a day-night cycle.
- Network-synced
```jsonc
{
  "Type": 20025, // SetOutsideDimensionData
  "DimensionIndex": 1,
  "Duration": 0.0,
  "Enabled": true,
  "DimensionData": {
    "IsOutside": true,
    "LightAzimuth": "Unchanged",
    "LightElevation": "Unchanged",
    "LightIntensity": "Unchanged",
    "AmbientIntensity": "Unchanged",
    "ReflectionsIntensity": "Unchanged",
    "GodrayRange": "Unchanged",
    "GodrayExponent": "Unchanged",
    "AtmosphereData": 0,
    "AtmosphereDensity": "Unchanged",
    "Exposure": "Unchanged",
    "AerialScale": "Unchanged",
    "MieScattering": "Unchanged",
    "MieG": "Unchanged",
    "MultipleScattering": "Unchanged",
    "CloudsData": 0,
    "CloudsCoverage": "Unchanged",
    "CloudsDensity": "Unchanged",
    "CloudsSharpness": "Unchanged",
    "CloudsShadowOpacity": "Unchanged",
    "CloudsTimescale": "Unchanged",
    "CloudsCrawling": "Unchanged",
    "CloudsFade": "Unchanged",
    "Sandstorm": "Unchanged",
    "SandstormEdgeA": "Unchanged",
    "SandstormEdgeB": "Unchanged",
    "SandstormMinFog": "Unchanged"
  }
}
```
If Enabled is false, transition back to the original settings over Duration.
```jsonc
{
  "Type": 20025,
  "DimensionIndex": 1,
  "Duration": 0.0,
  "Enabled": false
}
```

<details>
  <summary><b>Fields (expand)</b></summary>

These fields mimic DimensionDB's. The types `ValueBase` and `BoolBase` are identical and share the same functionality as the same types in [EEC](https://thunderstore.io/c/gtfo/p/hirnukuono/EEC_H/). By default, these fields are the string "Unchanged" and will use the current value of the corresponding fields in that dimension's DimensionDB.\
Largely untested, but you might be able to change the dimension data for reality with this? It seems that some dimension data for reality is null until you warp to another dimension or outright just not referenced by EnvironmentStateManager at all. 

**DimensionIndex**\
Required! Which dimension to run the event on.
- Type: eDimensionIndex (enum)
- Default: 0

**Duration**\
How long the transition should be. Instant if 0.
- Type: float
- Default: 0

**Enabled**\
If false, revert back to the orignial settings over Duration.
- Type: bool
- Default: true

**IsOutside**\
Enables the skybox and disables culling in the dimension.
- Type: bool
- Default: true

**LightAzimuth**\
Position of the sun in 360 degrees. [This](https://en.wikipedia.org/wiki/Azimuth) might help explain it better.
- Type: ValueBase (float)
- Default: "Unchanged"

**LightElevation**\
Sun elevation in 90 degrees.
- Type: ValueBase (float)
- Default: "Unchanged"

**LightIntensity**\
Sunlight intensity. 
- Type: ValueBase (float)
- Default: "Unchanged"

**AmbientIntensity**\
Ambient light intensity. 
- Type: ValueBase (float)
- Default: "Unchanged"

**ReflectionsIntensity**\
Global light reflection strength on the surface.
- Type: ValueBase (float)
- Default: "Unchanged"

**GodrayRange**\
How far godrays extend.
- Type: ValueBase (float)
- Default: "Unchanged"

**GodrayExponent**\
Godray strength.
- Type: ValueBase (float)
- Default: "Unchanged"

**AtmosphereData**\
AtmoshphereDB id to use for the dimension. Instantly transitions. If 0, uses the current AtmposhereDB for the dimension.
- Type: uint
- Default: 0

**AtmoshpereDensity**\
How thick the atmosphere is.
- Type: ValueBase (float)
- Default: "Unchanged"

**Exposure**\
Camera exposure. Makes the dimension feel more day or night. [This](https://en.wikipedia.org/wiki/Exposure_(photography)) might help explain it better.
- Type: ValueBase (float)
- Default: "Unchanged"

**AerialScale**\
Gives the atmosphere a denser feel.
- Type: ValueBase (float)
- Default: "Unchanged"

**MieScattering**\
Atmospheric particle density, similar to aerial.
- Type: ValueBase (float)
- Default: "Unchanged"

**MieG**\
Gives atmosphere a softer look.
- Type: ValueBase (float)
- Default: "Unchanged"

**MultipleScattering**\
Blend shadowed areas softer.
- Type: ValueBase (float)
- Default: "Unchanged"

**CloudsData**\
CloudsDB id to use for the dimension. Instantly transitions. If 0, uses the current CloudsDB for the dimension.
- Type: uint
- Default: 0

**CloudsCoverage**\
How much of the sky is covered by clouds.
- Type: ValueBase (float)
- Default: "Unchanged"

**CloudsDensity**\
How dense clouds are.
- Type: ValueBase (float)
- Default: "Unchanged"

**CloudsSharpness**\
Makes clouds sharper and not soft.
- Type: ValueBase (float)
- Default: "Unchanged"

**CloudsShadowOpacity**\
Controls if sunlight can go through clouds.
- Type: ValueBase (float)
- Default: "Unchanged"

**CloudsTimescale**\
Controls cloud movement speed.
- Type: ValueBase (float)
- Default: "Unchanged"

**CloudsCrawling**\
Controls cloud edge crawl speed.
- Type: ValueBase (float)
- Default: "Unchanged"

**CloudsFade**\
Controls distance you can see clouds.
- Type: ValueBase (float)
- Default: "Unchanged"

**Sandstorm**\
Seems to affect the fog? Idrk. Instantly transitions.
- Type: BoolBase
- Default: "Unchanged"

**SandstormEdgeA**
- Type: ValueBase (float)
- Default: "Unchanged"

**SandstormEdgeB**
- Type: ValueBase (float)
- Default: "Unchanged"

**SandstormMinFog**
- Type: ValueBase (float)
- Default: "Unchanged"

</details>

## SetExpeditionEnvironment
An event to change the environment wetness and dust settings for the dimension.
```jsonc
{
  "Type": 20026, // SetExpeditionEnvironment
  "DimensionIndex": 0,
  "EnvironmentData": {
    "EnvironmentWetness": "Unchanged",
    "UpdateColor": false,
    "DustColor": "white",
    "DustAlphaBoost": "Unchanged",
    "DustTurbulence": "Unchanged"
  }
}
```
Analogous RundownDB and DimensionDB. Unlike SetOutsideDimensionData, this event is not network-synced.
<details>
  <summary><b>Fields (expand)</b></summary>

**EnvironmentWetness**\
Gives everything a sheen as if soaking wet.
- Type: ValueBase (float)
- Default: "Unchanged"

**UpdateColor**\
Toggle to allow the dust color to be changed.
- Type: bool
- Default: false

**DustColor**\
Changes the color of dust particles.
- Type: Color

**DustAlphaBoost**\
Changes the strength and opacity of dust particles. Does nothing in reality.
- Type: ValueBase (float)
- Default: "Unchanged"

**DustTurbulence**\
The intensity in which the dust particles move around.
- Type: ValueBase (float)
- Default: "Unchanged"

</details>

## ClearWardenIntelQueue
An event to clear out queued warden intel. 
```jsonc
{
  "Type": 20027, // ClearWardenIntelQueue
  "Enabled": true,
  "SpecialBool": false
}
```
Setting Enabled to false blocks *most* warden intel from appearing.\
Any AWO event with SpecialBool set to truec can bypass this. Resets on level cleanup.

## ResetOnApproachDoor
An event to reset the EventsOnApproachDoor for a security door.
- AllowArrayableGlobalIndex
```jsonc
{
  "Type": 20028,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0
}
```
I advise against executing this event on the same door that triggered it (e.g. EventsOnApproach), because *why*? It will most likely fail and do nothing.

## FadeScreenInOut
An event to fade in or fade out the screen, similiar to the R8E2 ending.
```jsonc
{
  "Type": 20029,
  "FadeScreen": {
    "FadeColor": "black",
    "CurveTimeStart": 0.0,
    "CurveValueStart": 0.0,
    "CurveTimeEnd": 1.0,
    "CurveValueEnd": 1.0,
    "FadeSpeed": 1.0
  }
}
```
As soon as the fade time is completed, the fade effect will disable.
<details>
  <summary><b>Fields (expand)</b></summary>

This event uses an ease-in-and-out curve to animate the fade effect. 

**FadeColor**\
The color the fade effect will be.
- Type: Color
- Default: "black"

**CurveTimeStart**\
The start time for the ease curve.
- Type: float

**CurveValueStart**\
The start value for the ease curve (0.0 - 1.0).
- Type: float

**CurveTimeEnd**\
The end time for the ease curve.
- Type: float

**CurveValueEnd**\
The end value for the ease curve (0.0 - 1.0).
- Type: float

**FadeSpeed**\
How fast the fade effect will animate along the curve. 
- Type: float

</details>