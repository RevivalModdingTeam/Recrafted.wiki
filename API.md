# Recrafted API Documentation

### Drinkable items
In Recrafted you can create your own drinkable items, which will refill your thirst bar. In order to be able to do this, your item has to satisfy few conditions:
1. Your item must call `Item#onItemUseFinish`
2. Your item must have it's .json file in data/_yourModId_/drinkable.

The .json file can be named hovewer you like, but it needs to be written properly, otherwise it will be ignored during initialization.

Example json file with comments (these **cannot** be in the .json file!)

[Example file](https://github.com/RevivalModdingTeam/Recrafted/blob/master/src/main/resources/data/recrafted/drink/_example.json)
