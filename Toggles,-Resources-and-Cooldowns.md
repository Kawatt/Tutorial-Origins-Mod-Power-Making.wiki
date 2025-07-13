# Toggle

A [Toggle](https://origins.readthedocs.io/en/latest/types/power_types/toggle/) is a Power Type that returns `true` or `false` depending on its state, which can be changed with a **key press**.  

When a Toggle is `true`, it can also be said that it is On or Activated.  
When a Toggle is `false`, it can also be said that it is Off or Not Activated.  

> [!IMPORTANT]
> It is **not recommended** to use this power type to make a toggle that does _**not**_ use a **key press**. For how to do that continue reading.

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

## Toggling

Aside from using the key, you can also toggle the power using the [Toggle Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/toggle/)

```json
"entity_action": {
    "type": "origins:toggle",
    "power": "power_id"
}
```
With `"power_id"` being the identifier of the toggle power.

## Checking its Value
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

## Actions when Toggling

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

# Resource

A [Resource](https://origins.readthedocs.io/en/latest/types/power_types/resource/) is a Power Type that holds a number between a `"min"` and a `"max"`.

```json
{
    "type": "origins:resource",
    "min": 0,
    "max": 100,
    "hud_render": {
        "should_render": true
    }
}
```

## Changing its Value

To change the value of a resource, use the [Change Resource Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/change_resource/)
```json
"entity_action": {
    "type": "origins:change_resource",
    "resource": "power_id",
    "change": 1
}
```
With `"power_id"` being the id of the Resource power.

Use the `"operation"` field to change between changing and setting the resource:
```json
"entity_action": {
    "type": "origins:change_resource",
    "resource": "power_id",
    "operation": "set",
    "change": 0
}
```
With `"power_id"` being the id of the Resource power.

## Checking its Value

To read the value of a Resource, use the [Resource Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types/resource/).

```json
"condition": {
    "type": "origins:resource",
    "resource": "power_id",
    "comparison": "==",
    "compare_to": 0
}
```
With `"power_id"` being the id of the Resource power.

# Cooldown

A [Cooldown](https://origins.readthedocs.io/en/latest/types/power_types/cooldown/) is a Power Type that counts down from a number of ticks.

```json
{
    "type": "origins:cooldown",
    "cooldown": 200,
    "hud_render": {
        "should_render": true
    }
}
```
This cooldown will last for 10 seconds (a tick is 1/20th of a second).

> [!NOTE]
> Cooldowns from other powers (like [Active Self](https://origins.readthedocs.io/en/latest/types/power_types/active_self/)) can also be triggered and read from in the same way as described below.

## Start the Cooldown

To start the cooldown, use the [Trigger Cooldown Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/trigger_cooldown/).

```json
"entity_action": {
    "type": "origins:trigger_cooldown",
    "power": "power_id"
}
```

## Check Remaining Time

To check the value of a cooldown, use the [Resource Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types/resource/).
It uses its remaining ticks as the value.

This condition will return `true` if the cooldown is over:
```json
"condition": {
    "type": "origins:resource",
    "resource": "power_id",
    "comparison": "==",
    "compare_to": 0
}
```

This condition will return `true` if the cooldown is not over:
```json
"condition": {
    "type": "origins:resource",
    "resource": "power_id",
    "comparison": "!=",
    "compare_to": 0
}
```

# Resource as Toggle

[Resources](https://origins.readthedocs.io/en/latest/types/power_types/resource/) can be used as a [Toggle](https://origins.readthedocs.io/en/latest/types/power_types/toggle/) without a key.

```json
{
    "type": "origins:resource",
    "min": 0,
    "max": 1
}
```
A value of 0 means `false` and a value of 1 means `true`.

Change its value with [Change Resource](https://origins.readthedocs.io/en/latest/types/entity_action_types/change_resource/) and check its value with [Resource](https://origins.readthedocs.io/en/latest/types/power_types/resource/), as seen [above](#Resource).

# Cooldown for Powers without Cooldown

If a power doesn't have a cooldown, you can add one using the [Cooldown Power Type](https://origins.readthedocs.io/en/latest/types/power_types/cooldown/).

## Example
Example of a Creative Flight power with a cooldown:
```json
{
    "type": "apoli:multiple",
    "flight": {
        "type": "apoli:creative_flight",
        "condition": {
            "type": "apoli:resource",
            "resource": "*:*_cooldown",
            "comparison": "!=",
            "compare_to": 0
        }
    },
    "active": {
        "type": "apoli:active_self",
        "cooldown": 1,
        "entity_action": {
            "type": "apoli:trigger_cooldown",
            "power": "*:*_cooldown"
        },
        "key": "key.origins.primary_active",
        "hud_render": {
            "should_render": false
        },
        "condition": {
            "type": "apoli:resource",
            "resource": "*:*_cooldown",
            "comparison": "==",
            "compare_to": 0
        }
    },
    "cooldown": {
        "type": "apoli:cooldown",
        "cooldown": 200,
        "hud_render": {
            "should_render": true
        }
    }
}
```

## Using Inbuilt Cooldowns

This is a simplified version that uses the cooldown inbuilt in the Active Self to the same result:
```json
{
    "type": "apoli:multiple",
    "flight": {
        "type": "apoli:creative_flight",
        "condition": {
            "type": "apoli:resource",
            "resource": "*:*_active",
            "comparison": "!=",
            "compare_to": 0
        }
    },
    "active": {
        "type": "apoli:active_self",
        "cooldown": 200,
        "entity_action": {
            "type": "apoli:nothing"
        },
        "key": "key.origins.primary_active",
        "hud_render": {
            "should_render": true
        }
    }
}
```

## With Extra cooldown

Since the cooldown of the Active Self is longer than the one of the Cooldown, it wont be possible to start the Creative Flight power as soon as it's activation time is over.

The two cooldowns will be visible at the same time.
```json
{
    "type": "apoli:multiple",
    "flight": {
        "type": "apoli:creative_flight",
        "condition": {
            "type": "apoli:resource",
            "resource": "*:*_cooldown",
            "comparison": "!=",
            "compare_to": 0
        }
    },
    "active": {
        "type": "apoli:active_self",
        "cooldown": 400,
        "entity_action": {
            "type": "apoli:trigger_cooldown",
            "power": "*:*_cooldown"
        },
        "key": "key.origins.primary_active",
        "hud_render": {
            "should_render": true
        },
        "condition": {
            "type": "apoli:resource",
            "resource": "*:*_cooldown",
            "comparison": "==",
            "compare_to": 0
        }
    },
    "cooldown": {
        "type": "apoli:cooldown",
        "cooldown": 200,
        "hud_render": {
            "should_render": true
        }
    }
}
```

## One Cooldown after the Other

This power uses two cooldowns: 
- `"flighttime"`: The amount of time the Creative Flight power is active.
- `"cooldown"`: The amount of time to wait until the Creative Flight power can be activated again.

`"cooldown"` activates directly after `"flighttime"`.

```json
{
    "type": "apoli:multiple",
    "flight": {
        "type": "apoli:creative_flight",
        "condition": {
            "type": "apoli:resource",
            "resource": "*:*_flighttime",
            "comparison": "!=",
            "compare_to": 0
        }
    },
    "active": {
        "type": "apoli:active_self",
        "cooldown": 1,
        "entity_action": {
            "type": "apoli:trigger_cooldown",
            "power": "*:*_flighttime"
        },
        "key": "key.origins.primary_active",
        "hud_render": {
            "should_render": false
        },
        "condition": {
            "type": "apoli:and",
            "conditions": [
                {
                    "type": "apoli:resource",
                    "resource": "*:*_flighttime",
                    "comparison": "==",
                    "compare_to": 0
                },
                {
                    "type": "apoli:resource",
                    "resource": "*:*_cooldown",
                    "comparison": "==",
                    "compare_to": 0
                }
            ]
        }
    },
    "flighttime": {
        "type": "apoli:cooldown",
        "cooldown": 200,
        "hud_render": {
            "should_render": true
        }
    },
    "cooldown": {
        "type": "apoli:cooldown",
        "cooldown": 200,
        "hud_render": {
            "should_render": true
        }
    },
    "startother": {
        "type": "apoli:action_over_time",
        "interval": 1,
        "rising_action": {
            "type": "apoli:trigger_cooldown",
            "power": "*:*_cooldown"
        },
        "condition": {
            "type": "apoli:resource",
            "resource": "*:*_flighttime",
            "comparison": "==",
            "compare_to": 0
        }
    }
}
```