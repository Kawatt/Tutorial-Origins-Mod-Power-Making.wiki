Because `and` and `or` are common words, they can't be searched for in the wiki, but there's actions and conditions with those names.

# Multiple Actions (and)

To execute multiple actions at the same time, use the [And Action Type](https://origins.readthedocs.io/en/latest/types/meta_action_types/and/).

> [!NOTE]
> This is a Meta Action Type, this means it can be used inside **any** action and will inherit its context.  
> If you place an `origins:and` inside a `bientity_action`, the actions inside of it will still be a `bientity_action`, not an `entity_action`.

```json5
"action": {
    "type": "origins:and",
    "actions": [
        {
            //action 1
            //...
        },
        {
            //action 2
            //...
        },
        //...
    ]
}
```

> [!NOTE]
> The actions get executed at the same time, but in order. If you set the value of a resource to a value, then set it to a different one, the resource will always have the last value. But between those actions the resource will have the first value. (wip, need to revise)

# Multiple Conditions (and/or)

To detect for multiple conditions, use the [And Condition Type](https://origins.readthedocs.io/en/latest/types/meta_condition_types/and/) or [Or Condition Type](https://origins.readthedocs.io/en/latest/types/meta_condition_types/or/).

> [!NOTE]
> These are a Meta Condition Type, this means they can be used inside **any** condition and will inherit its context.  
> If you place an `origins:or` inside a `bientity_condition`, the conditions inside of it will still be a `bientity_condition`, not an `entity_condition`.

```json5
"condition": {
    "type": "origins:or",
    "conditions": [
        {
            //condition 1
            //...
        },
        {
            //condition 2
            //...
        },
        //...
    ]
}
```