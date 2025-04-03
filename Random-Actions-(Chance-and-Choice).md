The [Chance Action Type](https://origins.readthedocs.io/en/latest/types/meta_action_types/chance/) and [Choice Action Type](https://origins.readthedocs.io/en/latest/types/meta_action_types/choice/) can be used to randomize an action. So what's the difference?

> [!NOTE]
> These are a Meta Action Type, this means they can be used inside **any** action and will inherit its context.  
> If you place an `origins:chance` inside a `bientity_action`, the actions inside of it will still be a `bientity_action`, not an `entity_action`.

# Chance
[Chance](https://origins.readthedocs.io/en/latest/types/meta_action_types/chance/) will execute an action based on a probability.

If `"chance"` is 1, it will always execute the action. If it is 0, it will never execute the action.

When the action in `"action"` fails to execute, `"fail_action"` will execute instead.

I do not recommend to use Chance if you have more than two actions to choose from, instead use:

# Choice
[Choice](https://origins.readthedocs.io/en/latest/types/meta_action_types/choice/) will execute one action from a pool of actions.  

A choice action is formed by objects with an action and a weight.

The chance of the action being executed is determined by dividing the weight of the action to the sum of all weights of all the actions: `weight / sumOfAllWeights = chance`