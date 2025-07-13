# Toggle

A Toggle is a power that returns `true` or `false` depending on its state, which can be changed with a **key press**.  

When a Toggle is `true`, it can also be said that it is On or Activated.  
When a Toggle is `false`, it can also be said that it is Off or Not Activated.  

> [!IMPORTANT]
> It is **not recommended** to use this power type to make a toggle that does _**not**_ use a **key press**. For how to do that continue reading.

The most basic implementation of this power is by using the [Toggle Power Type](https://origins.readthedocs.io/en/latest/types/power_types/toggle/):

```json
{
    "type": "origins:toggle",
    "active_by_default": true,
    "key": {
        "key": "key.origins.primary_active"
    }
}
```

By themselves, toggles do not do anything and can't execute actions.

To make a power only work when the Toggle is `true` (or active), use the [Power Active Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types/power_active/).
```json
{
    "type": "origins:simple",
    "condition": {
        "type": "origins:power_active",
        "power": "power_id"
    }
}
```
With `"power_id"` being the identifier of the toggle power.

To make a toggle execute an action when toggled on or off, use the [Action Over Time Power Type](https://origins.readthedocs.io/en/latest/types/power_types/action_over_time/)
```json
{
    "type": "origins:action_over_time",
    "rising_action": {
        "type": "origins:execute_command",
        "command": "say The Toggle has been turned on"
    },
    "entity_action": {
        "type": "origins:execute_command",
        "command": "say The Toggle is currently on"
    },
    "falling_action": {
        "type": "origins:execute_command",
        "command": "say The Toggle has been turned off"
    },
    "interval": 4,
    "condition": {
        "type": "origins:power_active",
        "power": "power_id"
    }
}
```
With `"power_id"` being the identifier of the toggle power.