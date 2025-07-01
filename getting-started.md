# 🛠 Getting Started

Welcome to FabledEnchants! This page will guide you through installing the plugin, verifying dependencies, and getting your first enchantment working.

---

## ✅ Requirements

- Minecraft 1.16+ (1.20+ recommended)
- Java 17+
- A supported economy plugin (if using costs)
- (Optional) [[Fabled]] for skill-based enchantments

---

## 📦 Installation

1. Download `FabledEnchants.jar` from the Releases tab or your build.
2. Drop it into your server’s `plugins/` directory.
3. Restart the server to generate the plugin files.

---

## 🧩 Plugin Folder

After the first run, the following folder will be created:

```
plugins/
└── FabledEnchants/
    ├── config.yml
    ├── enchantability.yml
    ├── commands.yml
    ├── enchants/
    │   ├── custom/
    │   └── skill/
    └── data/
```

---

## ⚙️ Basic Setup

1. Open `config.yml` to adjust global settings:
    - Max enchantments per item
    - Whether anvils or fishing can apply enchantments
    - Default enchantment behaviors
2. Use `/fabledenchants reload` after editing any config.

---

## 🧪 First Enchantment

To test if the plugin is working:

1. Add a simple enchantment in `enchants/custom/TestEnchant.yml`:

    ```yaml
    name: "TestEnchant"
    description: "Just a test"
    effect:
      potion:
        type: SPEED
        duration: 60
        amplifier: 1
    ```

2. Give yourself an item with this enchantment in the lore:

    ```
    /give @p diamond_sword{display:{Lore:['{"text":"§bTestEnchant I"}']}} 1
    ```

3. Right-click or equip the item to see the effect.

---

## 🔁 Reloading

You can reload enchantments and settings live using:

```
/fabledenchants reload
```

Avoid editing files while the server is running unless you're using this command afterward.

---

## 🧩 Optional: Enable Fabled Integration

If Fabled is installed, FabledEnchants will auto-detect it.

To add a skill-based enchantment:

1. Place a `.yml` file in `enchants/skill/`:

    ```yaml
    skill: FireBurst
    ```

2. Add `&cFireBurst I` to item lore.

The skill will activate when the item is used.

---

## 🧵 Next Steps

- [[Configuration Guide|config]]
- [[Creating Custom Enchantments|creating-custom-enchants]]
- [[Converting Fabled Skills to Enchants|skill-enchants]]
