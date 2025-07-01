# 🧙 Welcome to the FabledEnchants Wiki

FabledEnchants is a powerful enchantment engine that brings fully customizable, scalable, and skill-based enchantments to your Minecraft server. It integrates with [Fabled](https://www.spigotmc.org/resources/fabled-an-rpg-engine-by-magemonkey-studio-formerly-proskillapi.91913/) for skill support and offers deep control over enchantment behavior, availability, and balance.

---

## 📚 Wiki Index

### 🛠 Getting Started
- [[Getting Started|getting-started]] – How to install the plugin, create your first enchantment, and link it to a Fabled skill.
- [[Configuration Guide|config]] – Full breakdown of the `config.yml` options and their gameplay impact.
- [[Enchantability System|enchantability]] – How enchantability values affect enchanting outcomes and item compatibility.

### ✨ Enchantments
- [[Creating Custom Enchantments|creating-custom-enchants]] – Learn to create enchantments from Fabled skills using YAML.
- [[Creating JAVA/API Enchantments|creating-java-api-enchants]] – Use Java to define full-featured, event-driven custom enchants.
- [[Enchantment Groups & Conflicts|enchant-groups]] – Prevent enchantment overlap by using group-based conflict logic.

### 🧑‍💻 Developer API
- [[Plugin API Overview|plugin-api-overview]] – Overview of the FabledEnchants API for registering enchants in code.
- [[Registering Enchants from Addons|registering-enchants-from-addons]] – Guide to building your own plugin that adds custom enchants.

### 🔐 Permissions & Commands
- [[Commands|commands]] – Full list of available commands, syntax, and permissions.
- [[Permissions|permissions]] – Permissions for players, enchant control, and admin usage.

### 🎒 Items & Customization
- [[Sample Items & Lore|sample-items-lore]] – Examples of enchanted items, lore formatting, and best practices.
- [[Advanced Item Configuration|advanced-item-configuration]] – Customize items with flags, model data, and built-in enchant bindings.

### ❓ Help
- [[FAQ|faq]] – Frequently asked questions, including setup tips and plugin behavior explanations.
- [[Troubleshooting|troubleshooting]] – Covers common issues such as enchantments not loading, missing skills, and YAML mistakes.

---

## 📂 Folder Structure

```
plugins/
└── FabledEnchants/
    ├── config.yml              # Main plugin configuration
    ├── enchantability.yml      # Enchantment scaling & rules
    ├── commands.yml            # Optional Bukkit command overrides
    ├── enchants/               # All enchantment definitions
    │   ├── custom/             # Manually created custom enchants
    │   └── skill/              # Enchants powered by Fabled skills
    └── data/                   # Runtime data (e.g. equipment cache)
```

---

> 💬 Need help? Join the [Discord server](https://discord.gg/6UzkTe6RvW)
