# 🛠 Getting Started

Welcome to FabledEnchants! This page will guide you through installing the plugin, verifying dependencies, and getting your first enchantment working.

---

## ✅ Requirements

The following plugins are **required** for FabledEnchants to function:

- [Fabled](https://www.spigotmc.org/resources/fabled-an-rpg-engine-by-magemonkey-studio-formerly-proskillapi.91913/)  
  Main RPG engine used for all skill logic.

- [Fabled Enchants (Addon)](https://www.spigotmc.org/resources/fabled-addon-fabled-enchants-by-magemonkey-studio-formerly-proenchantmetapi.98425/)  
  The enchantment layer that wraps skills as enchantments.

- [Codex (Core)](https://www.spigotmc.org/resources/codex-core-plugin-by-magemonkey-studio-formerly-promccore.93608/)  
  Required library for all MageMonkey Studio plugins.

---

## 📦 Installation

1. Download all three plugins listed above.
2. Place the `.jar` files into your server’s `plugins/` folder.
3. Restart the server to generate config files and directories.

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
    │   └── skill/              # Skill enchantment bindings to Fabled
    └── data/                   # Runtime data
```

---

## ⚙️ Basic Setup

1. Open `config.yml` to adjust global settings like:
    - Max enchantments per item
    - Enable/disable enchantments on anvils, fishing, etc.
    - Whether skill enchantments consume mana
2. Use `/fabledenchants reload` to apply changes.

→ See the [[Configuration Guide|config]] for complete details.

---

## 🧪 Creating Your First Skill-Based Enchantment

1. Visit [https://fabled.magemonkey.studio/](https://fabled.magemonkey.studio/) and create a skill.
2. Download the `.yml` file and place it in:

    ```
    plugins/Fabled/dynamic/skill/
    ```

3. Navigate to:

    ```
    plugins/FabledEnchants/enchants/skill/
    ```

4. Create a new file named after the enchantment you want (e.g. `FireBurst.yml`):

    ```yaml
    skill: FireBurst
    ```

    Replace `FireBurst` with the name of your skill (case-sensitive).

5. Start or reload your server. The file will now auto-fill with full enchantment configuration options.

---

## 🎮 Triggering Skill Enchantments

| Trigger       | Activation                  |
|---------------|------------------------------|
| `Cast`        | Right-click with item        |
| `Initialize`  | When equipping the item      |
| `Cleanup`     | When unequipping the item    |
| Other         | Behave as expected by the skill type |

---

## 🔁 Reloading

Use this command to reload plugin files while the server is running:

```
/fabledenchants reload
```

---

## 🧵 Next Steps

- [[Configuration Guide|config]]
- [[Creating Custom Enchantments|creating-custom-enchants]]
- [[Converting Fabled Skills to Enchants|skill-enchants]]
