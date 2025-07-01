# 🧙 Welcome to the FabledEnchants Wiki

FabledEnchants is a powerful enchantment engine that brings fully customizable, scalable, and skill-based enchantments to your Minecraft server. It integrates with [Fabled](https://www.spigotmc.org/resources/fabled-an-rpg-engine-by-magemonkey-studio-formerly-proskillapi.91913/)  for skill support and offers deep control over enchantment behavior, availability, and balance.

---

## 📚 Wiki Index

### 🛠 Getting Started
- [[Getting Started|getting-started]]
- [[Configuration Guide|config]]
- [[Enchantability System|enchantability]]

### ✨ Enchantments
- [[Creating Custom Enchantments|creating-custom-enchants]]
- [[Creating JAVA/API Enchantments|api-enchants]]
- [[Enchantment Groups & Conflicts|enchant-groups]]

### 🧑‍💻 Developer API
- [[Plugin API Overview|api]]
- [[Registering Enchants from Addons|plugin-integration]]

### 🔐 Permissions & Commands
- [[Commands|commands]]
- [[Permissions|permissions]]

### 💡 Examples & Use Cases
- [[Sample Items & Lore|examples]]
- [[Advanced Item Configuration|advanced-items]]

### ❓ Help
- [[FAQ|faq]]
- [[Troubleshooting|troubleshooting]]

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
