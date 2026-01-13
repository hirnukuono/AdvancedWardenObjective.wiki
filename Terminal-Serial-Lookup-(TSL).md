This feature allows you to get the 1-3 digit randomly-assigned serial number for any item in the game that can be queried on a terminal. Additionally, you can retreive the formatted zone alias number for zones in any dimension and layer.

## How To Use
In any text that is formatted by the game, such as the objective, subobjective, custom subobjectives, and warden intel, add the regex tag(s) for the items/zones you want to be inserted. Similar to how you would use the vanilla regex tags (internally referred to as text fragments) like `[SPECIAL_COMMAND]` or `[EXTRACTION_ZONE]`. TSL also works in security door text and in most AWO events which accept text.

In the following code block if the 0th terminal in (Dimension 0, Layer 0, LocalIndex 0)'s serial number was 123, the warden intel would be `Go to <color=orange>TERMINAL_123</color>`.
```json
{
  "Type": 0,
  "WardenIntel": "Go to [TERMINAL_0_0_0_0]"
}
```
The regex tag can be broken up as follows:
  - Enclosed in square brackets: []
  - The item name as it appears in terminals, in all caps: TERMINAL
  - The DimensionIndex, Layer, and LocalIndex delimated by underscores: 0_0_0
  - (Optional) That item's index in the zone, default 0th: 0

Another example:
```json
{
  "Type": 0,
  "WardenIntel": "The [BULKHEAD_KEY_0_1_3] is in [ZONE_0_1_3]"
}
```
Here, the warden intel would be `The <color=orange>BULKHEAD_KEY_99</color> is in <color=orange>ZONE 25</color>`, if the bulkhead key's serial number is 99 and the zone in (Dimension 0, Layer 1, LocalIndex 3)'s alias is 25.

Here is one more example!
```jsonc
{
  "Type": 20015,
  "MultiProgression": [ 
    {
      "CustomSubObjectiveHeader": "Go to [TERMINAL_0_0_0_0]", 
      "CustomSubObjective": "that is the first terminal", 
      "Index": 0, 
      "Priority": 1,
      "Layer": 1,
      "IsLayerIndependent": false,
      "OverrideTag": 0 
    }
  ]
}
```
![TSL_MP](https://github.com/user-attachments/assets/1267eb2b-1efb-4524-b847-0a5eac180be6)
![TSL_term](https://github.com/user-attachments/assets/97c30b0f-7c2e-4356-936d-40f0e575647c)

## How to use in your plugin
Make a call to `AWO.Modules.TSL.SerialLookupManager.ParseTextFragments(string input)`. If you don't want to directly reference the AWO assembly in your plugin, you can access it through GTFO.API.InteropAPI! 
```c#
string input = "Go to [ZONE_0_1_2]";
string? str = InteropAPI.Call("TSL.ParseTextFragments", input);
```
This will return null if [`InteropAPI`](https://github.com/GTFO-Modding/GTFO-API/blob/cd77914af9eee3a5d9106a4128c5fa3bc02d7ec0/GTFO-API/API/InteropAPI.cs) doesn't have the call registered, the same string if TSL found no regex tags or a new parsed string if there were any. Note that TSL is not initialized until on build done. `LG_SecurityDoor_Locks` are parsed on enter level.

## Important Note
  - TSL references the original spawn location, regardless of if the item is moved to a different location.
  - Some custom terminal items added by [ExtraObjectiveSetup](https://thunderstore.io/c/gtfo/p/Inas07/ExtraObjectiveSetup/) do not currently have a valid terminal inteface setup, so they may not appear via TSL. See [TerminalQueryAPI](https://thunderstore.io/c/gtfo/p/JarheadHME/TerminalQueryAPI/) for more info.
  - You can prefix the dimension/layer/zone, so long as it doesn't have any underscores or numbers.
  - Most multi-word terminal items are also accepted.

For convenience, here is a list of the enums vanilla uses for text fragments:
```
ITEM_SERIAL
ITEM_ZONE
ELEVATOR_ZONE
KEY_MAP
COUNT_REQUIRED
COUNT_CURRENT
EXTRACTION_ZONE
SPECIAL_COMMAND
ALL_ITEMS
RETRIEVE_FIRST_ITEM
UPLINK_ADDRESS
KEY_OBJECTIVES
ZONE_0
ZONE_1
ZONE_2
ZONE_3
ZONE_4
ZONE_5
ZONE_6
ZONE_7
ZONE_8
ZONE_9
ZONE_10
ZONE_11
ZONE_12
ZONE_13
ZONE_14
ZONE_15
ZONE_16
ZONE_17
ZONE_18
ZONE_19
ZONE_20
```