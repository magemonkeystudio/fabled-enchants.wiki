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

## 🗂 Plugin Folder Structure

```
plugins/
└── FabledEnchants/
    ├── config.yml              # Main config
    ├── enchantability.yml      # Enchantment scaling rules
    ├── commands.yml            # Bukkit command bindings
    ├── enchants/
    │   ├── custom/             # Custom enchantment files
    │   └── skill/              # Skill-based enchantment bindings
    └── data/                   # Runtime data
```

---

## ⚙️ Basic Setup

1. Open `config.yml` to adjust global settings like:
    - Max enchantments per item
    - Enabling enchantments via anvils/fishing
    - Whether skill enchantments require mana
2. Use `/fabledenchants reload` to apply changes.

→ See the [[Configuration Guide|config]] for complete details.

---

## 🧪 Creating Your First Enchantment (Skill-Based)

1. Go to [https://fabled.magemonkey.studio/](https://fabled.magemonkey.studio/) and create a custom skill.
2. Download your skill file and place it into:

    ```
    plugins/Fabled/dynamic/skill/
    ```

3. Open this folder:

    ```
    plugins/FabledEnchants/enchants/skill/
    ```

4. Create a new `.yml` file named after the enchantment you want (e.g. `FireBurst.yml`), and put the following inside:

    ```yaml
    skill: FireBurst
    ```

    Replace `FireBurst` with your skill’s name (case-sensitive).

5. Start or reload the server. The `.yml` file will auto-populate with all available customization options for that enchantment.

---

## 🎮 Triggering Enchantments

| Trigger       | Activation                  |
|---------------|------------------------------|
| `Cast`        | Right-click with item        |
| `Initialize`  | When equipping the item      |
| `Cleanup`     | When unequipping the item    |
| Other events  | Behave normally              |

These depend on the skill type (e.g. passive, skillshot, target skill) defined in Fabled.

---

## 🔁 Reloading

Run this to apply changes live:

```
/fabledenchants reload
```

---

## 🧵 Next Steps

- [[Configuration Guide|config]]
- [[Creating Custom Enchantments|creating-custom-enchants]]
- [[Converting Fabled Skills to Enchants|skill-enchants]]
