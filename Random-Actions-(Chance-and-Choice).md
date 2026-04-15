The [Chance Meta Action Type](https://origins.readthedocs.io/en/latest/types/meta_action_types/chance/) and [Choice Meta Action Type](https://origins.readthedocs.io/en/latest/types/meta_action_types/choice/) can be used to randomize an action. So what's the difference?

> [!NOTE]
> These are Meta Action Types, this means they can be used inside _**any**_ action and will _**inherit**_ its context.  
> If you place an `origins:chance` inside a `bientity_action`, the actions inside of it will still be a `bientity_action`, not an `entity_action`.

# Chance
[Chance](https://origins.readthedocs.io/en/latest/types/meta_action_types/chance/) will execute an action based on a probability.

If `"chance"` is 1, it will always execute the action. If it is 0, it will never execute the action.

When the action in `"action"` fails to execute, `"fail_action"` will execute instead.

Example:
```json
"entity_action": {
    "type": "origins:chance",
    "action": {
        "type": "origins:set_on_fire",
        "duration": 5
    },
    "chance": 0.4
}
```
There is a 40% or 4/10 chance of this action setting the target on fire.

it is not recommended to use Chance if you have **more than two** actions to choose from, instead use:

# Choice
[Choice](https://origins.readthedocs.io/en/latest/types/meta_action_types/choice/) will execute one action from a pool of actions.  

A choice action is formed by objects with an `"action"` and a `"weight"`.

An object with a higher weight will be chosen more often than one with a low weight.

The exact chance of the action being executed is determined by dividing the weight of the action to the sum of all weights of all the actions: `weight / sumOfAllWeights = chance`

Examples:
```json
"entity_action": {
    "type": "origins:choice",
    "actions": [
        {
            "element": {    
                "type": "origins:apply_effect",
                "effect": {
                    "effect": "minecraft:regeneration",
                    "amplifier": 1,
                    "duration": 100
                }
            },
            "weight": 70
        },
        {
            "element": {
                "type": "origins:set_on_fire",
                "duration": 8
            },
            "weight": 30
        }
    ]
}
```
Because the sum of the weights is 100 (30 + 70), the regeneration effect has a 70% chance to trigger, and the set fire a 30%. The result would be the same if 7 and 3 were used instead.

```json
"entity_action": {
    "type": "origins:choice",
    "actions": [
        {
            "element": {    
                "type": "origins:apply_effect",
                "effect": {
                    "effect": "minecraft:regeneration",
                    "amplifier": 1,
                    "duration": 100
                }
            },
            "weight": 1
        },
        {
            "element": {    
                "type": "origins:apply_effect",
                "effect": {
                    "effect": "minecraft:poison",
                    "amplifier": 1,
                    "duration": 100
                }
            },
            "weight": 1
        }
        {
            "element": {    
                "type": "origins:apply_effect",
                "effect": {
                    "effect": "minecraft:strength",
                    "amplifier": 1,
                    "duration": 100
                }
            },
            "weight": 1
        }
    ]
}
```
This entity action will give the target a random effect between regeneration, poison and strength.  
All effects have the same chance to trigger (1/3). If another effect was added with the same weight, the chances **between all** effects would still remain the same (1/4).