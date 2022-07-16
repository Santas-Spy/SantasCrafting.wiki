This is where you will make your custom items. The structure is as follows
```yaml
placeholder:
  type: <type>
  enchantments:
    1:
      type: <enchantment name>
      level: <level>
  name: "<name>"
  lore:
    line1: <Line 1>
    line2: <Line 2>
    line3: <Line 3>
  flags: [flag1, flag2, flag3]
  recipe:
    line1: [X, X, X]
    line2: [X, X, X]
    line3: [X, X, X]
    gives: <amount>
```
Each section is optional aside from `type`. If `type` is missed it will default to stone. Lore, Recipe, Enchantments and Flags aren't needed to make an item. These sections can also be in any order

* `placeholder` is the name of the custom item. This is what will show up in `/santascrafting list` and what is used in `/santascrafting give`.
* `enchantments` is a list of enchantments to apply to the item. The type should be their name as listed [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html), and their level is what level of enchantment to apply.
* `name` is the name to apply to the item that will be shown in the inventory
* `lore` is the lore to apply to the item. This can be done just adding more lines. (note that you dont need to name these lines line1 line2 line3 etc, they can be named anything as long as they are different)
* `flags` is where you can apply flags to the item, a list of which can be found [here]
(https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)
* `recipe` is where you can make a custom recipe for this item. The lines are set out to look like the grid of a crafting table to make it easier. IT IS IMPORTANT THAT YOU DO NOT CHANGE THE NAME OF THESE LINES! They must be kept as line1, line2, line3 in this case!
  * In order to make a recipe put the names of the items you want to use as part of the recipe in the slot you want them to go
  * If using a custom item, use its placeholder name, prefixed by `CUSTOM:` (eg, if i have a custom item with placeholder Super-Stone and i want to use it in the recipe, I would put it as CUSTOM:Super-Stone)
  * If you want a slot to be empty, leave it as X or x but dont leave it completely blank
  * gives: is the amount of your item the recipe will result in

Example:
```yaml
Knockback-Stick:
  type: stick
  name: "&cKnockback Stick"
  lore: 
    line1: Knock your foes into tomorrow
  enchantments:
    1:
      type: knockback
      level: 99
  recipe:
    line1: [X, X, X]
    line2: [CUSTOM:Knockback-Juice, stick, CUSTOM:Knockback-Juice]
    line3: [X, X, X]
    gives: 1
``` 
This will create a stick with the name Knockback Stick that has knockback lvl 99 on it. It will have the lore 'Knock your foes into tomorrow' and can be crafted by combining 1 stick with 2 other custom items named Knockback-Juice
