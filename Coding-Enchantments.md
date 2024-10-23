## Overview
EnchantmentAPI provides a simple code API to let you create your own custom enchantments.

## Creating an Enchantment
### Enchantment Class
The first thing you need to do in order to create a new enchantment is create a new class that extends CustomEnchantment.  
  
`public class LifestealEnchantment extends CustomEnchantment`
  
The constructor takes in two arguments:  
  
String 	the name of the enchantment (must be unique to other custom enchantments else it won't register)  
String 	the description for your enchantment in the detailed list and the book
### Extra Settings
CustomEnchantment provides a number of setters to configure your enchantment. You can call any of the following in your constructor:  
## Enchantment Properties

| Name                    | Setter                              | Description                                                                 |
|-------------------------|-------------------------------------|-----------------------------------------------------------------------------|
| Natural Items            | `addNaturalItems(Material...)`      | Specifies the items the enchantment can be obtained on.                     |
| Weight                   | `setWeight(double)`                 | Defines how common the enchantment is.                                      |
|                         | `setWeight(Material, double)`       | Sets specific weights for certain materials.                                |
| Group                    | `setGroup(String)`                  | Specifies a conflict group; enchantments in the same group cannot coexist.  |
| Stackable                | `setCanStack(Boolean)`              | Determines whether multiple items with the enchantment stack their effects. |
| Table Enabled            | `setTableEnabled(Boolean)`          | Controls whether the enchantment can be obtained via enchantment tables.    |
| Max Level                | `setMaxLevel(int)`                  | Defines the max obtainable level of the enchantment.                        |
|                         | `setMaxLevel(int, int)`             | Sets different max levels for anvils and tables.                            |
| Combine Cost             | `setCombineCostPerLevel(int)`       | Sets the level cost for merging the enchantment onto another item.          |
| Min Enchanting Level      | `setMinEnchantingLevel(double)`     | Sets the minimum modified enchantment level needed to receive the enchantment. |
| Enchant Level Scale Factor| `setEnchantLevelScaleFactor(double)`| Adjusts the scale factor for each additional enchantment rank.              |
| Enchantment Level Buffer  | `setEnchantLevelBuffer(double)`     | Sets how many levels after the max scaled amount the enchantment remains obtainable. |

### Enchantment Effects
Next, you can create whatever effects for the enchantment you want by overriding one or more of a few methods.
```yaml
// Applies when hitting something
applyOnHit(LivingEntity, LivingEntity, int, EntityDamageByEntityEvent)

// Applies when being hit
applyDefense(LivingEntity, LivingEntity, int, EntityDamageEvent)

// Applies when breaking a block
applyBreak(Player, Block, int BlockEvent)

// Applies when left/right clicking or stepping on pressure plates
applyInteractBlock(Player, int, PlayerInteractEvent)

// Applies when an item with the enchantment is equipped or held
applyEquip(Player, int)

// Applies when an item with the enchantment is unequipped or no longer held
applyUnequip(Player, int)

// Applies when clicking on an entity
applyInteractEntity(Player, int, PlayerInteractEntityEvent)

// Applies when launching a projectile
applyProjectile(LivingEntity, int, ProjectileLaunchEvent)
```
Each of these methods is optional, but you can use as many as you want (e.g. a chestplate that conjures lightning when you attack, reflects damage when you are attacked, and causes diamonds to drop from every block you break with only one enchantment is possible). In order to use one of these, simply override it and throw in whatever effect you want like this: 
```yaml
     // An on-hit enchantment example
    @Override
    public void applyOnHit(LivingEntity user, LivingEntity target, int enchantLevel, EntityDamageByEntityEvent, event) {

        // Gain health depending on enchantment level
        user.setHealth(Math.max(user.getMaxHealth(), user.getHealth() + enchantLevel));
    }
```