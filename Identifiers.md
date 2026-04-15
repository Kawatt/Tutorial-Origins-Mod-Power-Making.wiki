An **Identifier** or **Id** is the unique name used to identify a power.  
(They're also used to identify other things like origins and items, but for the sake of simplicity I will only be talking about powers).

If a power is in the location `data/mypack/powers/mypower.json`, its identifier will be `mypack:mypower`
- `mypack` is the **Namespace**
- `mypower` is the name of the Json file

It's also possible for the power file to be inside a **sub-folder**:  
- Location: `data/kwtorigins/powers/advantages/fly.json`  
- Identifier: `kwtorigins:advantages/fly`

If the power is a sub-power in a [Multiple](https://origins.readthedocs.io/en/latest/types/power_types/multiple/) you write a `_` in-between the name of the file, and the name of the sub-power:  
Location: `namespace:subfolder/mypower`
```json
{
    "type": "origins:multiple",
    "aresource": {
        "type": "origins:resource",
        "min": 0,
        "max": 100
    }
}
```
Identifier of the resource `"aresource"`: `namespace:subfolder/mypower_aresource`

> [!TIP]
> You can always make sure you're using the correct Identifier by using the `/power` command in-game and seeing what it autocompletes to.

# Placeholder or Wildcard (`*`)

The symbol `*` can be used to replace certain parts of an identifier so that it always matches with its current location.  
This is especially useful when you want a power that will work regardless of where it's placed, and when working inside multiples.

Instead of: `namespace:thing`  
You can do: `*:thing`
(but only when inside the `namespace` folder)

## Examples

Multiple power that edits a resource sub-power inside of it:
```json
{
    "type": "origins:multiple",
    "res": { //The resource subpower
        "type": "origins:resource",
        "min": 0,
        "max": 10
    },
    "fill": {
        "type": "origins:action_over_time",
        "entity_action": {
            "type": "origins:change_resource",
            "resource": "*:*_res", //Changing the resource subpower
            "change": 1
        },
        "interval": 20
    },
    "deplete": {
        "type": "origins:active_self",
        "entity_action": {
            "type": "origins:change_resource",
            "resource": "*:*_res",
            "change": -10
        },
        "cooldown": 20,
        "hud_render": {
            "should_render": false
        }
        "condition": {
            "type": "origins:resource",
            "resource": "*:*_res", //Checking the value of the resource subpower
            "comparison": "==",
            "compare_to": 10
        }
    }
}
```

Resource power that changes itself:
```json
{
    "type": "origins:resource",
    "min": 0,
    "max": 100,
    "min_action": {
        "type": "origins:change_resource",
        "resource": "*:*",
        "change": 100
    }
}
```
This resource will set itself to 100 when reaching its minimum value