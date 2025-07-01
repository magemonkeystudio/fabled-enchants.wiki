# ☕ Creating JAVA/API Enchants

FabledEnchants supports creating fully custom enchantments via Java by extending the `CustomEnchantment` class. This allows complete control over enchantment behavior using Bukkit events and logic.

---

## 🧱 Creating an Enchantment

The first thing you need to do is create a new class that extends `CustomEnchantment`:

```java
public class LifestealEnchantment extends CustomEnchantment {
    public LifestealEnchantment() {
        super("Lifesteal", "Restore health when dealing damage");
    }
}
```

- The constructor takes two arguments:
  - `String` — the name of the enchantment (must be unique to other custom enchantments)
  - `String` — the description used in the detailed list and enchantment book

---

## ⚙️ Extra Settings

`CustomEnchantment` provides several setters to configure your enchantment. These can be called inside the constructor:

| Name                    | Setter                                 | Description |
|-------------------------|----------------------------------------|-------------|
| **Natural Items**       | `addNaturalItems(Material...)`         | What items the enchantment can be obtained on |
| **Weight**              | `setWeight(double)`<br>`setWeight(Material, double)` | How common the enchantment is. You can specify weights for specific materials as well. |
| **Group**               | `setGroup(String)`                     | Specifies a conflict group. Enchantments in the same group can't be obtained on the same item |
| **Stackable**           | `setCanStack(Boolean)`                 | Whether or not multiple items having the enchantment stack their effects |
| **Table Enabled**       | `setTableEnabled(Boolean)`             | Whether or not the enchantment is obtainable via enchantment tables |
| **Max Level**           | `setMaxLevel(int)`<br>`setMaxLevel(int, int)` | The maximum obtainable level of the enchantment from either anvils or enchantment tables |
| **Combine Cost**        | `setCombineCostPerLevel(int)`          | How many levels it costs to merge this enchantment onto another item |
| **Min Enchanting Level**| `setMinEnchantingLevel(double)`        | The minimum modified enchantment level needed to receive this enchantment |
| **Enchant Level Scale** | `setEnchantLevelScaleFactor(double)`   | Modified enchantment levels between each additional enchantment rank |
| **Enchant Level Buffer**| `setEnchantLevelBuffer(double)`        | How many levels after the max scaled amount until the enchantment is no longer obtainable |

---

## ⚡ Enchantment Effects

You can define behavior by overriding any of the following methods:

```java
// Applies when hitting something
applyOnHit(LivingEntity user, LivingEntity target, int level, EntityDamageByEntityEvent event)

// Applies when being hit
applyDefense(LivingEntity user, LivingEntity attacker, int level, EntityDamageEvent event)

// Applies when breaking a block
applyBreak(Player user, Block block, int level, BlockEvent event)

// Applies when left/right clicking or stepping on pressure plates
applyInteractBlock(Player user, int level, PlayerInteractEvent event)

// Applies when an item with the enchantment is equipped or held
applyEquip(Player user, int level)

// Applies when an item with the enchantment is unequipped or no longer held
applyUnequip(Player user, int level)

// Applies when clicking on an entity
applyInteractEntity(Player user, int level, PlayerInteractEntityEvent event)

// Applies when launching a projectile
applyProjectile(LivingEntity user, int level, ProjectileLaunchEvent event)
```

Each of these methods is optional, and you can override as many as you need.

---

## 🧪 Example: On-Hit Lifesteal

```java
@Override
public void applyOnHit(LivingEntity user, LivingEntity target, int enchantLevel, EntityDamageByEntityEvent event) {
    // Gain health depending on enchantment level
    user.setHealth(Math.max(user.getMaxHealth(), user.getHealth() + enchantLevel));
}
```

Each method gives you access to the original event, allowing you to modify or cancel it as needed.

---

## ✅ Registration

Register your enchantment in your plugin’s `onEnable()` method:

```java
EnchantmentAPI.registerCustomEnchantment(new LifestealEnchantment());
```

This is required for the enchantment to load and be recognized by FabledEnchants.

---
