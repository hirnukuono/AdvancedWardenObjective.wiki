# Terminal Serial Lookup (TSL)
This feature allows you to be able to get the 1-3 digit randomly-assigned serial number for any item in the game that can be queried on a terminal. Additionally, you can retreive the zone alias number for zones in any dimension and layer.

## How To Use
In any text that is formatted by the game, such as the objective, subobjective, custom subobjectives, and warden intel, simply add regex tags for the items/zones you want to be inserted. Similar to how you would use the vanilla regex tags (internally referred to as text fragments), like `[SPECIAL_COMMAND]` or `[EXTRACTION_ZONE]`. TSL also works in security door text. 
```jsonc
"EventsOnElevatorLand": [
  {
    "Type": 0,
    "WardenIntel": "Go to [TERMINAL_0_0_0_0]"
  }
]
```
Warden intel might be `"Go to <color=orange>TERMINAL_123</color>"`, if that terminal's serial number were 123.
\
The regex tag can be broken up as follows:
  - Enclosed in square brackets: []
  - The item name as it appears in terminals: TERMINAL
  - The DimensionIndex, Layer, and LocalIndex delimated by underscores: 0_0_0
  - (Optional) That item's index in the zone, default 0th: 0
\
Another example:
```jsonc 
"EventsOnElevatorLand": [
  {
    "Type": 0,
    "WardenIntel": "The [BULKHEAD_KEY_0_1_3] is in [ZONE_0_1_3]"
  }
]
```
Warden intel might be `"The <color=orange>BULKHEAD_KEY_99</color> is in <color=orange>ZONE 25</color>"`, if the BH key's serial number was 99 and the zone in (Reality, Secondary, Zone_3)'s alias was 25.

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

## Important Note
  - TSL references the original spawn location, regardless if the item is moved to a different location.
  - Some custom terminal items added by `ExtraObjectiveSetup` do not currently have a valid TerminalInteface setup, so they may not appear via TSL.
  - You can prefix the dimension/layer/zone, so long as it doesn't have any underscores or numbers.
  - Most multi-word terminal items are also accepted.
  - For convenience, here is a list of the enums vanilla uses for text fragments.
```
ITEM_SERIAL,
ITEM_ZONE,
ELEVATOR_ZONE,
KEY_MAP,
COUNT_REQUIRED,
COUNT_CURRENT,
EXTRACTION_ZONE,
SPECIAL_COMMAND,
ALL_ITEMS,
RETRIEVE_FIRST_ITEM,
UPLINK_ADDRESS,
KEY_OBJECTIVES,
ZONE_0,
ZONE_1,
ZONE_2,
ZONE_3,
ZONE_4,
ZONE_5,
ZONE_6,
ZONE_7,
ZONE_8,
ZONE_9,
ZONE_10,
ZONE_11,
ZONE_12,
ZONE_13,
ZONE_14,
ZONE_15,
ZONE_16,
ZONE_17,
ZONE_18,
ZONE_19,
ZONE_20
```