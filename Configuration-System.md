Most up-to-date information is inside `config/hungryanimals_example/readme.txt`. 

Hungry Animals focuses on providing variety of configurations. Therefore its configuration system is necessarily complicated. This article will help you to figure out mysterious files and let you configure details of Hungry Animals.

Hungry Animals uses JSON format, not Forge's built-in config. JSON is used in vanilla Minecraft so you might be familiar with JSON already.

On this page, I am going to explain AIs, attributes, food preferences, and loot tables. These 4 categories are directly related to manipulating animals.

# AI
AI is a set of instructions to order each animal in Minecraft world. Internal implementation of AI is too complicated to adjust in config file so you can just specify "AI Type" by config. There are 1 JSON file for each corresponding animals in `config/hungryanimals/ais`. Here's an example.

`config/hungryanimals/ais/chicken.json`

    {
        "type" : "herbivore"
    }

This JSON file specifies chicken's AI as `herbivore`. Inside `type` field, predefined types can only be specified. Please refer following paragraph to check possible AI types.

## AI Types

Right now, Hungry Animals have only 2 AI types, `herbivore` and `pig`. `carnivore` will be added soon.

+ `herbivore` : AI for herbivores. The animal becomes passive and to be frightened by players. They will eat blocks and items but not other animals.
+ `pig` : AI for pigs. It is almost identical to `herbivore` but the animals will also follow carrot on a stick.
+ `horse` : AI for horses. They have mounting game AI for taming.
+ `llama` : AI for llamas. They do ranged attack, and also have mounting game AI.

# Attribute

Attributes are properties on mobs and players. For the details of attribute itself refer this [page](http://minecraft.gamepedia.com/Attribute). Hungry Animals added lots of attributes to animals. These values can be adjusted by configuration system. Similarly to AI, 1 JSON file exists for each animal, inside `config/hungryanimals/attributes`. Let's see an example.

`config/hungryanimals/attributes/minecraft#pig.json`

    {
        "hungryanimals.hunger_weight_bmr" : 0.001993798,
        "hungryanimals.hunger_weight_normal" : 100,
        "hungryanimals.hunger_stomach_digest" : 0.005981395,
        "hungryanimals.hunger_stomach_max" : 10.0,
        "hungryanimals.courtship_weight" : 0.0,
        "hungryanimals.courtship_probability" : 0.05,
        "hungryanimals.courtship_stomach_condition" : 0.8,
        "hungryanimals.excretion_factor" : 0.02,
        "hungryanimals.child_weight" : 25,
        "generic.maxHealth" : 20,
        "generic.movementSpeed" : 0.25
    }

This JSON file will set each attribute's base value to indicated number. Brief explanations of each attribute are listed below. You can also check other documents for their details.

## Attribute List

+ `hungryanimals.hunger_weight_bmr` : It is an amount of weight which an animal consumes every second (20 tick). 
+ `hungryanimals.hunger_weight_normal` : It is a standard of weight of an animal.
+ `hungryanimals.hunger_stomach_digest` : It is amount of food digested every second
+ `hungryanimals.hunger_stomach_max` : It is the size of stomach. Animals can store more food than this.
+ `hungryanimals.courtship_weight` : It is an amount of weight which an animal consumes every time it falls in love.
+ `hungryanimals.courtship_probability` : It is a probability from 0 to 1 which determines how frequent an animal falls in love.
+ `hungryanimals.courtship_stomach_condition` : It is a ratio of stomach to maximum stomach which an animal starts to fall in love. It ranges from 0(empty) to 1(full)
+ `hungryanimals.excretion_factor` : It is an amount of excretion value which an animal accumulates every time it consumes hunger. Larger value will make animals to excrete more.
+ `hungryanimals.child_weight` : It is an amount of weight which an animal consumes every it spawns baby.

# Food Preferences
Food preferences determine which food animals are attracted, eat. There are two kinds of food preferences. One is 'item', and the other is 'block'.

## Item
Item Preferences are saved under `config/hungryanimals/food_preferences/item`. There are json files for each animals inside this directory. Let't take a look into `config/hungryanimals/food_preferences/item/pig.json`

`config/hungryanimals/food_preferences/item/pig.json`

    [
        {
            "item": {
                "name": "minecraft:wheat"
            },
            "hunger": 50
        },
        {
            "item": {
                "name": "minecraft:reeds"
            },
            "hunger": 20
        }
    ]

Usually, animals can eat multiple types of items, so item food preferences are lists. Each object inside the list contains 'item' and 'hunger' field. 'item' field specifies item to eat, 'hunger' field specifies the amount of hunger gained. Additionally, inside 'item' field, you can specify 'damage'. Following item object indicates 'Lapis Lazuli'

    "item": {
        "name": "minecraft:dye",
        "damage": 4
    }

Animals eat and are attracted to the items on their corresponding lists. They actively move to eat fallen items, and handed items. Players can feed the animals with the items. Wild animals are less attracted.

## Block
Block Preferences are saved under `config/hungryanimals/food_preferences/block`. There are json files for each animals inside this directory. Let't take a look into `config/hungryanimals/food_preferences/block/pig.json`

`config/hungryanimals/food_preferences/block/pig.json`

    [
        {
            "block": {
                "name": "minecraft:tallgrass",
                "type": "tall_grass"
            },
            "hunger": 15
        },
        {
            "block": {
                "name": "minecraft:tallgrass",
                "type": "fern"
            },
            "hunger": 15
        },
        {
            "block": {
                "name": "minecraft:carrots",
                "age": 7
            },
            "hunger": 40
        }
    ]

It's familiar, right? Everything is similar to item preferences, but there are 'block' not 'item'. 'block' field obviously indicates type of block to eat. Unlike to 'item', 'block' has fields like 'type', 'age'. This sub-fields are properties of block. 

Animals break these blocks to eat. Most wild animals gain hunger from blocks only. If you remove 'tallgrass' from the list, wild animals will starve to death.

# Loot Table

# Recipe - Animal Glue

Animal glue is obtained by right clicking water filled cauldron with items like leather, tendon, and bone. Animal glue is used to make composite wood which can make floor covers and trough. Items needed to make cauldron and number of animal glues obtained can be configured.

`config/hungryanimals/recipes/animalglue.json`

    [
        {
            "item" : {
                "name" : "minecraft:leather"
            },
            "count" : 6
        },
        {
            "item" : {
                "name" : "hungryanimals:tendon"
            },
            "count" : 4
        },
        {
            "item" : {
                "name" : "minecraft:bone"
            },
            "count" : 2
        }
    ]

Animal glue recipe consists of multiple recipes, so JSON file is basically a list. Each entry is a recipe which has 'item' and 'count' field. 'item' field indicates ingredient to make animal glue, and 'count' filed indicates number of animal glues obtained.

# World

There are configurable constants which are not related to each animal species. These values are stored at `config/hungryanimals/world.json` They are related to excreta, grass growth, and disease.

+ `erosion_probability` : Excreta and manure block are eroded naturally. Higher value -> Faster erosion.
+ `erosion_probability_on_hay` : `erosion_probability` on hay floor block. Usually higher than `erosion_probability`
+ `fermentation_probability` : Excreta block ferments into manure block. Higher value -> Faster fermentation.
+ `fertilization_probability` : Excreta and manure block fertilize block underneath, which makes sand to dirt, dirt to grass.  Higher value -> Faster fertilization.
+ `disease_probability` : Excreta block infects nearby animals. Higher value -> More disease.
+ `grass_probability` : Grass grows on grass block naturally. Higher value -> Faster growth.
+ `ripening_probability` : Niter bed block ripens into niter. Higher value -> Faster ripening.

# Animal

