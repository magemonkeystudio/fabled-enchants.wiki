# 📦 Registering Enchants from Addons

This page explains how to create a plugin addon that registers custom enchantments using the FabledEnchants API.

---

## 🧱 Prerequisites

Your plugin must:

- Declare a dependency on `FabledEnchants` in `plugin.yml`
- Include `FabledEnchants` in the classpath (provided scope)

```yaml
depend: [FabledEnchants]
```

---

## 🔨 Step-by-Step

### 1. Extend `CustomEnchantment`

Create your own enchant class:

```java
public class Shadowstep extends CustomEnchantment {
    public Shadowstep() {
        super("Shadowstep", "Dash behind your target");
        setMaxLevel(1);
        setTableEnabled(true);
        addNaturalItems(Material.DIAMOND_SWORD);
    }

    @Override
    public void applyOnHit(LivingEntity user, LivingEntity target, int level, EntityDamageByEntityEvent event) {
        user.teleport(target.getLocation().add(0, 0, -1));
    }
}
```

---

### 2. Register Your Enchant in `onEnable()`

```java
@Override
public void onEnable() {
    EnchantmentAPI.registerCustomEnchantment(new Shadowstep());
}
```

You can register multiple enchantments this way.

---

## 🧪 Testing

Once compiled and placed in the `/plugins` folder alongside FabledEnchants:

- Start your server.
- Use `/enchants add <enchant> <level>` to test.
- Observe expected behavior in-game.

---

## 🔁 Reloading

Java/API-based enchantments are loaded on server startup. You must restart the server to add or remove them.

---

## 📘 See Also

- [[Plugin API Overview|plugin-api-overview]]
- [[Creating JAVA/API Enchants|creating-java-api-enchants]]
