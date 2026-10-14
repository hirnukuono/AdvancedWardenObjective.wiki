This feature allows you to retrieve the 1-3 digit randomly-assigned serial number for any item in the game that can be queried on a terminal. Additionally, you can extract the uplink address and formatted zone alias number for terminals and zones in any dimension or layer. Enable Verbose logging in the config to see a list of every item TSL found in the level.

## How To Use
In any text that is formatted by the game, such as the objective, subobjective, custom subobjectives, and warden intel, add the regex tag(s) for the items/zones you want to be inserted. Similar to how you would use the vanilla regex tags (internally referred to as text fragments) like `[SPECIAL_COMMAND]` or `[EXTRACTION_ZONE]`. TSL also works in security door text, terminal text, and in most AWO events which accept a text field.

The regex tag is structured similiarly to how the world event objects for security door speakers, and can be broken up as follows:
1. Enclosed in square brackets: []
2. The item name as it appears in terminals, in all caps: TERMINAL
3. The DimensionIndex, Layer, and LocalIndex delimated by underscores: 0_0_0
4. (Optional) That item's index in the zone, default 0th: 0

See the following code block. We are trying to get the third terminal in the elevator zone in reality.
```json
{
  "Type": 0,
  "WardenIntel": "Go to [TERMINAL_0_0_0_2]"
}
```
Another example. Here we want the bulkhead key from the zone in reality, secondary, with local index 3. Note that distributed items' order is ambiguous.
```json
{
  "Type": 0,
  "WardenIntel": "The [BULKHEAD_KEY_0_1_3] is in [ZONE_0_1_3]"
}
```
Here is one more example. This time we want the first terminal in dimension index 1, main, with local index 0.
```jsonc
{
  "Type": 20015,
  "MultiProgression": [ 
    {
      "CustomSubObjectiveHeader": "Go to [TERMINAL_1_0_0_0]", 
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

### Misc
- Zone alias format: `[ZONE_0_0_0]`
- Uplink address format (EOS & IPv6 supported): `[UPLINK_0_0_0_0]` same as the terminal format `[TERMINAL_0_0_0_0]`
- Reads terminal command help text and post-output text.

![TSL_MP](https://github.com/user-attachments/assets/1267eb2b-1efb-4524-b847-0a5eac180be6)
![TSL_term](https://github.com/user-attachments/assets/97c30b0f-7c2e-4356-936d-40f0e575647c)

## How to use in your plugin
Make a call to `AWO.Modules.TSL.SerialLookupManager.ParseTextFragments(string input)`. If you don't want to directly reference the AWO assembly in your plugin, you can access it through GTFO.API.InteropAPI:
```c#
string input = "Go to [ZONE_0_1_2]";
string? str = InteropAPI.Call("TSL.ParseTextFragments", input);
```
This will return null if [`InteropAPI`](https://github.com/GTFO-Modding/GTFO-API/blob/cd77914af9eee3a5d9106a4128c5fa3bc02d7ec0/GTFO-API/API/InteropAPI.cs) doesn't have the call registered, the same string if TSL found no regex tags, or a new parsed string if there were any. Note that TSL is not initialized until after on build done. `LG_SecurityDoor_Locks` and terminal text are parsed on enter level.

## Important Note
- TSL references the original spawn location, regardless of if the item is moved to a different location. It does not update mid-level.
- TSL is setup after `GTFO.API.LevelAPI.OnBuildDone` in `AmorLib.Events.LevelEvents.OnBuildDoneLate`. 
- Custom items are supported. See [TerminalQueryAPI](https://thunderstore.io/c/gtfo/p/JarheadHME/TerminalQueryAPI/) for more info.
- You can prefix the dimension/layer/zone as long as the prefix doesn't have any underscores or numbers.
- Most multi-word terminal items are also accepted.
- Some items do not have serial numbers. For example: the MWP and HSU activator machines. These items are not implicitly supported by TSL, but can be modified to become compatible.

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