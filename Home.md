Welcome to the Tutorial-Origins-Mod-Power-Making wiki!

The objective of this wiki is to be more practical than the official origins wiki, focusing on examples and applications, the how to go about stuff instead of the what the thing does.

# What is a Datapack?

A datapack is a folder or zip file used to configure a number of features of Minecraft. 

They can be used to define or modify among others advancements, dimensions, enchantments, loot tables, recipes, structures, biomes... and most importantly, powers, origins and layers.

You can get more information about them in the [Minecraft Wiki](https://minecraft.wiki/w/Data_pack).

# What is a Power?

Powers are added by the mod [Apoli](https://github.com/apace100/apoli), which comes bundled within Origins. You can grant powers to any [Living Entity](https://minecraft.wiki/w/Entity#Types_of_entities) to give them extra functionality.

You can manage powers using the [`/power`](https://origins.readthedocs.io/en/latest/misc/commands/power/) command, which is the main way to grant them without using origins.

Powers exist outside Origins. You can make a power that is not in any origin and use powers from other datapacks in your origins.

# What is an Origin?

Origins are **collections of powers** with a name, icon, description, impact, etc.  
They have to be inside a Layer to work, and can only be given to players.

An Origin will grant the player the powers it has in its list using their id as the source.

# What is an Origin Layer?

Layers are collections of origins.

You can only have one Origin per Layer. Origins can be in multiple Layers at the same time. It is posible to have the same origin twice, and this will not result in having the same powers twice.

# What is a Source?

Sources tell from where a power comes from.

If a power is granted from two different sources, the effects of the power dont duplicate. The power will only be revoked when it has no more sources.

When granting a power from a command, the source defaults to `apoli:command`. When a power is granted from an Origin, the source will be the identifier of the origin.

For example, if you have the Arachnid Origin, the `origins:fragile` power will be added with the source `origins:arachnid`, and you will lose 3 hearts.   
If you then add `origins:fragile` with a command, the power will have both the `origins:arachnid` and `apoli:command` sources, but you will remain at minus 3 hearts, instead of 6.  
If you then choose a different origin, `origins:fragile` will lose the `origins:arachinid` source, but you'll still have minus 3 hearts since the `apoli:command` source remains.  
Revoking the power with the source `àpoli:command` will finally reset you to full health.