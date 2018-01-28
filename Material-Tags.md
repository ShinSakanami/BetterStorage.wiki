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

If you want your item compatible with vanilla game and Better Storage mod, use the material tags in the lists below.

# Better Storage Tags

Here are the tags of every filter in Better Stockpile:

**Resources**
* Wood: _stockpile_wood wood resource_
* Stone: _stockpile_stone stone resource_
* Clay: _stockpile_clay clay resource_

**Ore**
* Copper Ore: _stockpile_ore copper_
* Tin Ore: _stockpile_ore tin_
* Iron Ore: _stockpile_ore iron_
* Silver Ore: _stockpile_ore silver_
* Gold Ore: _stockpile_ore gold_
* Coal Ore: _stockpile_ore coal_

**Refined Metal**
* Copper Ingot: _stockpile_refined_ore copper ingot_
* Tin Ingot: _stockpile_refined_ore tin ingot_
* Bronze Ingot: _stockpile_refined_ore bronze ingot_
* Iron Ingot: _stockpile_refined_ore iron ingot_
* Steel Ingot: _stockpile_refined_ore steel ingot_
* Silver Ingot: _stockpile_refined_ore silved ingot_
* Gold Ingot: _stockpile_refined_ore gold ingot_
* Bronze Gear: _stockpile_refined_ore bronze gear_
* Iron Gear: _stockpile_refined_ore iron gear_
* Gold Flakes: _stockpile_refined_ore gold_flakes_

**Animal Parts**
* Fur Pelts: _stockpile_animal_part pelt_
* Wool: _stockpile_animal_part wool_
* Feathers: _stockpile_animal_part feather_
* Skins: _stockpile_animal_part skin_
* Bones: _stockpile_animal_part bone_

**Plants**
* Brightbell Flower: _stockpile_plant brightbell_
* Frostsnap Flower: _stockpile_plant frostsnap_
* Cactus Flower: _stockpile_plant cactus_flower_
* Silkweed Bundle: _stockpile_plant silkweed_
* Saplings: _stockpile_plant tree_

**Cloth, etc.**
* Thread: _stockpile_refined_weaver thread_
* Cloth: _stockpile_refined_weaver cloth_
* Leather: _stockpile_refined_weaver leather_

**Construction**
* Doors: _stockpile_portal door_
* Windows: _stockpile_portal window_
* Fences: _stockpile_defense fence_
* Gates: _stockpile_defense gate_
* Traps & Turrets: _stockpile_defense gizmo_

**Furniture**
* Chairs: _stockpile_furniture chair_
* Tables: _stockpile_furniture table_
* Beds: _stockpile_furniture bed_
* Decorative Furniture: _stockpile_furniture decorative_
* Supply & Finished Work Containers: _stockpile_furniture containers_
* Storage Containers: _stockpile_furniture crate_
* Decorations: _stockpile_decoration decoration_
* Light Sources: _stockpile_decoration light_source_

**Equipment**
* Talismans and Workbenches: _stockpile_tool_
* Melee Weapons: _stockpile_weapon melee_weapon_
* Ranged Weapons: _stockpile_weapon ranged_weapon_
* Light Armor: _stockpile_equipment light_armor_
* Heavy Armor: _stockpile_equipment heavy_armor_
* Worker Outfits: _stockpile_equipment worker_outfit_

**Consumables**
* Healing Items: _stockpile_consumable healing_item_
* Energy Tonic: _stockpile_consumable energy_tonic_
* Stamina Tonic: _stockpile_consumable stamina_tonic_
* Courage Tonic: _stockpile_consumable courage_tonic_
* Strength Tonic: _stockpile_consumable strength_tonic_
* Seeds: _stockpile_consumable seeds_

**Raw Veggie**
* Turnip: _stockpile_raw_food turnip_
* Carrot: _stockpile_raw_food carrot_
* Pumpkin: _stockpile_raw_food pumpkin_
* Corn: _stockpile_raw_food corn_
* Gourd: _stockpile_raw_food gourd_
* Prickly Pear: _stockpile_raw_food pear_
* Watermelon: _stockpile_raw_food watermelon_
* Berries: _stockpile_raw_food berry_

**Raw Meat**
* Jerky: _stockpile_cooking_ingredient jerky_
* Mutton: _stockpile_cooking_ingredient mutton_
* Poyo Meat: _stockpile_cooking_ingredient poyo_meat_

**Prepared Veggie**
* Veggie Stew & Tagine: _stockpile_prepared_food stew vegetarian_
* Fried Eggs: _stockpile_prepared_food fried_eggs_
* Bread: _stockpile_prepared_food bread_

**Prepared Meat**
* Meat Stew & Tagine: _stockpile_prepared_food stew meat_
* Omelette: _stockpile_prepared_food omelette_
* Roast Mutton: _stockpile_prepared_food roast_mutton_
* Roast Poyo: _stockpile_prepared_food roast_poyo_
* Poyo Pot Pie: _stockpile_prepared_food poyo_pot_pie_

**Ingredients**
* Corn Meal: _stockpile_cooking_ingredient corn_meal_
* Flour: _stockpile_cooking_ingredient flour_
* Egg: _stockpile_cooking_ingredient egg_
* Wheat: _stockpile_cooking_ingredient wheat_

**Animal Feed**
* Poyo Feed: _stockpile_cooking_ingredient animal_feed poyo_feed_bag_
* Rabbit Feed: _stockpile_cooking_ingredient animal_feed rabbit_feed_
* Sheep Feed: _stockpile_cooking_ingredient animal_feed sheep_feed_

**Items Piles**
* Wood Pile: _stockpile_wood wood resource_pile_
* Stone Pile: _stockpile_stone stone resource_pile_
* Clay Pile: _stockpile_clay clay resource_pile_
* Wheat Pile: _stockpile_cooking_ingredient wheat_pile_

**Wealth**
* Gold Chests: _stockpile_gold_money_
* Trophies: _stockpile_trophy_
* Quest Items: _stockpile_quest_items_

**Garbage**
* Rotten Foods: _stockpile_rotten_food_

# Vanilla Tags

For reference, here are the tags of every filter in vanilla Stonehearth Alpha 23:

**Storage Containers**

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

**Input/Output Containers**

**Resources**
* Wood: _wood resource_
* Stone: _stone resource_
* Clay: _clay resource_

**Ore**
* Copper Ore: _copper ore resource_
* Tin Ore: _tin ore resource_
* Iron Ore: _iron ore resource_
* Silver Ore: _silver ore resource_
* Gold Ore: _gold ore resource_
* Coal Ore: _coal ore resource_

**Refined Metal**
* Copper Ingot: _copper ingot resource_
* Tin Ingot: _tin ingot resource_
* Bronze Ingot: _bronze ingot resource_
* Iron Ingot: _iron ingot resource_
* Silver Ingot: _silved ingot resource_
* Gold Ingot: _gold ingot resource_
* Gold Flakes: _gold_flakes resource_

**Animal Parts**
* Fur Pelts: _resource animal_part pelt_
* Wool: _resource animal_part wool_
* Feathers: _resource animal_part feather_

**Plants**
* Brightbell Flower: _resource plant brightbell_
* Frostsnap Flower: _resource plant frostsnap_
* Cactus Flower: _resource plant cactus_flower_
* Silkweed Bundle: _resource plant silkweed_

**Cloth, etc.**
* Thread: _resource refined_cloth thread_
* Cloth: _resource refined_cloth cloth_
* Leather: _resource refined_cloth leather_

**Raw Foods**
* Turnip: _raw_food turnip_
* Carrot: _raw_food carrot_
* Pumpkin: _raw_food pumpkin_
* Corn: _raw_food corn_
* Gourd: _raw_food gourd_
* Prickly Pear: _raw_food pear_
* Watermelon: _raw_food watermelon_
* Berries: _raw_food berry_

**Cooking**
* Corn Meal: _cooking_ingredient corn_meal_
* Flour: _cooking_ingredient flour_
* Jerky: _cooking_ingredient jerky_
* Mutton: _cooking_ingredient mutton_
* Poyo Meat: _cooking_ingredient poyo_meat_
* Egg: _cooking_ingredient egg_
* Wheat: _cooking_ingredient wheat_