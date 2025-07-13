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

## Check Value of Toggle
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

## Changing value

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

## Checking Value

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