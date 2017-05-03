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


