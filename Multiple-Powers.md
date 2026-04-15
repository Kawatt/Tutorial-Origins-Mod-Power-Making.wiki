The [Multiple](https://origins.readthedocs.io/en/latest/types/power_types/multiple/) Power Type allows you to define multiple powers in the same file.  
Those powers are comonly referred to as **sub-powers**.

Multiples are most powerful when used for powers that need others to work (like resources, toggles, cooldowns...). Especially when used alongside [Placeholders](https://github.com/Kawatt/Tutorial-Origins-Mod-Power-Making/wiki/Identifiers#placeholder-or-wildcard-).

When the super-power (where the `origins:multiple` power type is used) is added to the entity, all sub-powers are added automatically.

> [!WARNING]
> If you wish to check for an entity condition for the entire super-power, you would have to check for the said entity condition in every sub-power of the super-power.

# Identifiers

You can reference sub-powers by using the identifier of the super-power and the identifier of the sub-power, split by an underscore (`_`).  
If the file is in `data/namespace/powers/multiple.json` and the subpower is called `"subpower"`, the identifier will be `namespace:multiple_subpower`.

You can give any name to a subpower as long as it follows the namespace limitations (https://minecraft.wiki/w/Identifier#Legal_characters) and is not already taken by another field ("name", "description"...)

# Example

Arachnid's Climbing:
```json
{
  "type": "origins:multiple",
  "toggle": {
    "type": "origins:toggle",
    "key": {
      "key": "key.origins.primary_active",
      "continuous": false
    }
  },
  "climbing": {
    "type": "origins:climbing",
    "condition": {
      "type": "origins:and",
      "conditions": [
        {
          "type": "origins:power_active",
          "power": "*:*_toggle"
        },
        {
          "type": "origins:or",
          "conditions": [
            {
              "type": "origins:and",
              "conditions": [
                {
                  "type": "origins:sneaking",
                  "inverted": true
                },
                {
                  "type": "origins:collided_horizontally"
                }
              ]
            },
            {
              "type": "origins:and",
              "conditions": [
                {
                  "type": "origins:sneaking"
                },
                {
                  "type": "origins:or",
                  "conditions": [
                    {
                      "type": "origins:block_collision",
                      "offset_x": 0.01,
                      "offset_z": 0.01
                    },
                    {
                      "type": "origins:block_collision",
                      "offset_x": -0.01,
                      "offset_z": -0.01
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  }
}
```
