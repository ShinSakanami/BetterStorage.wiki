In Stonehearth, items are sorted in storage with the help of Material Tags. Each item has a list of tags in its JSON file. Each stockpile filter has a similar list. When a Hearthling picks up an item, he/she will search the nearest stockpile with an active filter containing one or more tags from the item's tags.

For example, a filter with "stockpile_ore iron" as tags will accept any item with "stockpile_ore" AND "iron" in its tags. But an item with just "stockpile_ore" will be denied.

A stockpile set to the "All" filter will accept any item, regardless its tags.

# How to set item tags

An item should have the following code in its JSON file to be picked up and sorted by Hearthlings:

`{`<br>
`"entity_data": {`<br>
    `"stonehearth:catalog": {`<br>
      `"material_tags": "put your tags here"`<br>
    `}`<br>
  `}`<br>
`}`

This is also required in vanilla game!

If you want your item compatible with vanilla game and Better Storage mod, use the material tags in the two lists below.

# BetterStockpile Tags

Here are the tags of every filter in Better Stockpile:

**Resources**
* Wood: _stockpile_wood_
* Stone: _stockpile_stone_
* Clay: _stockpile_clay_
* Ore: _stockpile_ore_

**Plants**
* Fibers: _stockpile_plant fiber_
* Herbs: _stockpile_plant herb_
* Saplings: _stockpile_plant tree_
* Sprouts & Seeds: _stockpile_plant sprout_

**Animal Parts**
* Pelts: _stockpile_animal_part pelt_
* Skins: _stockpile_animal_part skin_
* Feathers: _stockpile_animal_part feather_
* Wool: _stockpile_animal_part wool_
* Bones: _stockpile_animal_part bone_

**Construction**
* Doors & Windows: _stockpile_portal_
* Furniture: _stockpile_furniture_
* Fences & Gates: _stockpile_defense crafted_
* Decorations: _stockpile_decoration decoration_
* Light Sources: _stockpile_decoration light_source_
* Traps & Turrets: _stockpile_defense trap_
* Food & Drink Sources: _stockpile_food_source_

**Refined Craftables**
* Thread: _stockpile_refined_weaver thread_
* Cloth: _stockpile_refined_weaver cloth_
* Leather: _stockpile_refined_weaver leather_
* Components: _stockpile_refined_component_

**Equipment**
* Talismans and Workbenches: _stockpile_tool_
* Melee Weapons: _stockpile_weapon melee_weapon_
* Ranged Weapons: _stockpile_weapon ranged_weapon_
* Light Armor: _stockpile_equipment light_armor_
* Heavy Armor: _stockpile_equipment heavy_armor_
* Outfits: _stockpile_equipment outfit_

**Consumables**
* Healing Items: _stockpile_consumable healing_item_
* Tonics: _stockpile_consumable tonic_
* Medicine: _stockpile_consumable medicine_

**Food & Drink**
* Raw Fruits & Vegetables: _stockpile_raw_food_
* Raw Meat: _stockpile_cooking_ingredient meat_
* Cooked Veggie Foods: _stockpile_prepared_food vegetarian_
* Cooked Meat Foods: _stockpile_prepared_food meat_
* Drinks: _stockpile_drink_
* Rotten Foods: _stockpile_rotten_food_

**Ingredients**
* Raw Ingredients: _stockpile_cooking_ingredient raw_ingredient_
* Refined Ingredients: _stockpile_cooking_ingredient refined_ingredient_
* Wheat: _stockpile_cooking_ingredient wheat_

**Animal Feed**
* Kibble: _stockpile_prepared_food kibble_
* Poyo Feed: _stockpile_cooking_ingredient animal_feed poyo_feed_bag_
* Rabbit Feed: _stockpile_cooking_ingredient animal_feed rabbit_feed_
* Sheep Feed: _stockpile_cooking_ingredient animal_feed sheep_feed_
* Pig Feed (Stonehearth Cafe/Frostfeast): _stockpile_cooking_ingredient animal_feed pig_feed_
* Yak Feed (Stonehearth Cafe): _stockpile_cooking_ingredient animal_feed yak_feed_

**Wealth**
* Gold Chests: _stockpile_gold_money_
* Trophies: _stockpile_trophy_
* Quest Items: _stockpile_quest_items_

# Vanilla Tags

For reference, here are the tags of every filter in vanilla Stonehearth Alpha 22.5:

**Resources**
* Wood: _stockpile_wood_
* Stone: _stockpile_stone_
* Clay: _stockpile_clay_
* Ore: _stockpile_ore_
* Animal Pelts and Skins: _stockpile_animal_part_
* Plants: _stockpile_plant_

**Construction**
* Doors & Windows: _stockpile_portal_
* Furniture: _stockpile_furniture_
* Defenses: _stockpile_defense_
* Decorations: _stockpile_decoration_

**Tools & Goods**
* Talismans and Workbenches: _stockpile_tool_
* Thread, Cloth, and Leather: _stockpile_refined_weaver_
* Metal Bars: _stockpile_refined_ore_
* Weapons: _stockpile_weapon_
* Armor and Other Equipment: _stockpile_equipment_
* Healing Items and Other Consumables: _stockpile_consumable_

**Food & Drink**
* Raw Foods: _stockpile_raw_food_
* Cooked Foods: _stockpile_prepared_food_
* Cooking Ingredients and Animal Feed: _stockpile_cooking_ingredient_

**Wealth**
* Gold Chests: _stockpile_gold_money_
* Trophies: _stockpile_trophy_

