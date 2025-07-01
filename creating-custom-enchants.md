# 🛠 Creating Custom Enchantments

FabledEnchants allows you to turn any [Fabled](https://www.spigotmc.org/resources/fabled-an-rpg-engine-by-magemonkey-studio-formerly-proskillapi.91913/) skill into a custom enchantment. This page explains how to wrap a Fabled skill and generate a fully editable enchantment file.

---

## 🧭 Workflow Overview

1. **Create a Fabled skill** using [https://fabled.magemonkey.studio/](https://fabled.magemonkey.studio/)
2. Save your skill file to:
   ```
   plugins/Fabled/dynamic/skill/
   ```
3. Create a `.yml` file in:
   ```
   plugins/FabledEnchants/enchants/custom/
   ```
   Add the following line:
   ```yaml
   skill: Lifesteal
   ```
   Replace `Lifesteal` with the exact name of your Fabled skill.
4. **Restart your server**. The file will automatically populate with full enchantment configuration options.

---

## 📄 Auto-Generated Enchant File

After restarting the server, FabledEnchants will convert your skill reference into a complete enchantment definition file.

👉 See the [[Custom Enchant File Reference|custom-enchant-file]] for a full breakdown of all generated settings.

This includes:
- Display name and lore
- Max level and enchanting behavior
- Item restrictions
- Weights and rarity
- Cooldowns and right-click settings

---

## 🧪 Example Setup

### 1. Create a skill called `Lifesteal` in Fabled Studio  
Export it and place the `.yml` in:

```
plugins/Fabled/dynamic/skill/Lifesteal.yml
```

### 2. Create a new file:

```
plugins/FabledEnchants/enchants/custom/Lifesteal.yml
```

Add:
```yaml
skill: Lifesteal
```

### 3. Restart the server  
FabledEnchants will auto-generate a full enchantment file for customization.

---

## 🔄 Reloading

> ⚠️ There is **no reload command** for enchantments. You **must restart the server** to generate or apply changes to custom enchant files.

---
