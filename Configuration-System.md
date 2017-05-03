Hungry Animals focuses on providing variety of configurations. Therefore its configuration system is necessarily complicated. This article will help you to figure out mysterious files and let you configure details of Hungry Animals.

Hungry Animals uses JSON format, not Forge's built-in config. JSON is used in vanilla Minecraft so you might be familiar with JSON already.

On this page, I am going to explain AIs, attributes, food preferences, and loot tables. These 4 categories are directly related to manipulate animals.

# AI
AI is a set of instructions to order each animal in Minecraft world. Internal implementation of AI is too complicated to adjust in config file so you can also specify "AI Type" by config. There are 1 JSON file for each corresponding animals in `config/hungryanimals/ais`. Here's an example.

`config/hungryanimals/ais/chicken.json`

    {
        "type" : "herbivore"
    }

This JSON file specifies chicken's AI as `herbivore`. Inside `type` field, predefined types can only be specified. Please refer following paragraph to check possible AI types.

## AI Types

Right now, Hungry Animals have only 2 AI types, `herbivore` and `pig`. `carnivore` will be added soon.

+ `herbivore` : AI for herbivores. The animal becomes passive and to be frightened by players. They will eat blocks and items but not other animals.
+ `pig` : AI for pigs. It is almost identical to `herbivore` but the animals will also follow carrot on a stick.

# Attribute

Attributes are properties on mobs and players. For the details of attribute itself refer this [page](http://minecraft.gamepedia.com/Attribute). Hungry Animals added lots of attributes to animals. These values can be adjusted by configuration system. Similarly to AI, 1 JSON file exists for each animal, inside `config/hungryanimals/attributes`. Let's see an example.

`config/hungryanimals/attributes/pig.json`

    {
        "hungryanimals.hunger_bmr" : { "value" : 0.004, "register" : true},
        "hungryanimals.hunger_max" : { "value" : 400, "register" : true},
        "hungryanimals.courtship_hunger" : { "value" : 20, "register" : true},
        "hungryanimals.courtship_probability" : { "value" : 0.0025, "register" : true},
        "hungryanimals.courtship_hungerCondition" : { "value" : 0.8, "register" : true},
        "hungryanimals.excretion_factor" : { "value" : 0.02, "register" : true},
        "hungryanimals.child_hunger" : { "value" : 100, "register" : true},
        "generic.maxHealth" : { "value" : 20, "register" : false},
        "generic.movementSpeed" : { "value" : 0.25, "register" : false}
    }
