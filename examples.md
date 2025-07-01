# 🧾 Sample Items & Lore

This page showcases how custom enchantments appear on items and how their lore is structured. You can use these examples to help format your own items or troubleshoot enchantment display issues.

---

## 🧪 Enchanted Sword Example

```yaml
type: DIAMOND_SWORD
name: "&bKnightblade"
lore:
  - "&7A weapon of noble blood"
  - "&eLifesteal I"
  - "&cFlameAura II"
enchantments:
  - Lifesteal: 1
  - FlameAura: 2
```

**In-Game Result:**

- The item is named **Knightblade** in aqua.
- Lore lines include:
  - _"A weapon of noble blood"_ (flavor)
  - _"Lifesteal I"_ (custom enchant)
  - _"FlameAura II"_ (custom enchant)

---

## 🛡️ Enchanted Chestplate Example

```yaml
type: NETHERITE_CHESTPLATE
name: "&5Voidplate"
lore:
  - "&8Forged in the abyss"
  - "&bAbsorbShield III"
enchantments:
  - AbsorbShield: 3
```

This item includes a defense enchantment with a visible level and custom lore.

---

## 🎣 Enchanted Fishing Rod Example

```yaml
type: FISHING_ROD
name: "&aMystic Rod"
lore:
  - "&7Catches rare magical fish"
  - "&dTreasureHunter I"
enchantments:
  - TreasureHunter: 1
```

---

## 💬 Lore Formatting Notes

- Enchantment entries are automatically added to lore by FabledEnchants.
- Lore defined in your YAML file (like "Forged in the abyss") appears above or below enchantments.
- Enchantment names and levels are colored according to their rarity and config settings.

---

## ⚠ Custom Enchantments and Lore

You do **not** need to manually add enchantment lore in your item YAML. FabledEnchants automatically appends:

```text
<EnchantmentName> <RomanLevel>
```

based on active enchantments.

Use manual lore lines for flavor text only.

---

## 🎨 Lore Style Tips

- Use `&7` for gray flavor text
- Use color codes that match enchant theme (e.g., `&c` for fire, `&a` for healing)
- Keep lore short and readable

---

## 📁 Where to Use This

Custom items can be defined in any plugin that supports item configuration, including:

- Weekly shop/item configs
- Skill rewards
- Loot crates
- Custom drops

Just ensure `enchantments:` matches the name and level of a registered enchant.

---
