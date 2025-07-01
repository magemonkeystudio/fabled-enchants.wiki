# 📈 Enchantability System

The `enchantability.yml` file controls how likely different item types are to receive enchantments from natural sources such as the enchanting table or fishing. Each item group is assigned an `enchantability` score — higher scores increase the chance and strength of enchantments.

Located at:  
```
plugins/FabledEnchants/enchantability.yml
```

---

## 🧠 What Is Enchantability?

Enchantability affects how enchantments are applied in non-command scenarios like enchanting tables and fished loot.  
- Higher `enchantability` → more likely to get enchantments and better ones
- Lower `enchantability` → fewer or weaker enchantments

This is especially useful for balancing gameplay across material tiers.

---

## 🗂 Full Default Configuration

```yaml
'wooden-tool': 
  types: 
    - 'WOODEN_AXE'
    - 'WOODEN_HOE'
    - 'WOODEN_PICKAXE'
    - 'WOODEN_SHOVEL'
    - 'WOODEN_SWORD'
  enchantability: 15

'stone-tool': 
  types: 
    - 'STONE_AXE'
    - 'STONE_HOE'
    - 'STONE_PICKAXE'
    - 'STONE_SHOVEL'
    - 'STONE_SWORD'
  enchantability: 5

'iron-armor': 
  types: 
    - 'IRON_BOOTS'
    - 'IRON_CHESTPLATE'
    - 'IRON_HELMET'
    - 'IRON_LEGGINGS'
  enchantability: 9

'iron-tool': 
  types: 
    - 'IRON_AXE'
    - 'IRON_HOE'
    - 'IRON_PICKAXE'
    - 'IRON_SHOVEL'
    - 'IRON_SWORD'
  enchantability: 14

'golden-armor': 
  types: 
    - 'GOLDEN_BOOTS'
    - 'GOLDEN_CHESTPLATE'
    - 'GOLDEN_HELMET'
    - 'GOLDEN_LEGGINGS'
  enchantability: 25

'golden-tool': 
  types: 
    - 'GOLDEN_AXE'
    - 'GOLDEN_HOE'
    - 'GOLDEN_PICKAXE'
    - 'GOLDEN_SHOVEL'
    - 'GOLDEN_SWORD'
  enchantability: 22

'diamond-armor': 
  types: 
    - 'DIAMOND_BOOTS'
    - 'DIAMOND_CHESTPLATE'
    - 'DIAMOND_HELMET'
    - 'DIAMOND_LEGGINGS'
  enchantability: 10

'diamond-tool': 
  types: 
    - 'DIAMOND_AXE'
    - 'DIAMOND_HOE'
    - 'DIAMOND_PICKAXE'
    - 'DIAMOND_SHOVEL'
    - 'DIAMOND_SWORD'
  enchantability: 10

'leather-armor': 
  types: 
    - 'LEATHER_BOOTS'
    - 'LEATHER_CHESTPLATE'
    - 'LEATHER_HELMET'
    - 'LEATHER_LEGGINGS'
  enchantability: 15

'chainmail-armor': 
  types: 
    - 'CHAINMAIL_BOOTS'
    - 'CHAINMAIL_CHESTPLATE'
    - 'CHAINMAIL_HELMET'
    - 'CHAINMAIL_LEGGINGS'
  enchantability: 12

default: 1
```

---

## 💡 Notes

- Group names (`'iron-tool'`, `'diamond-armor'`, etc.) are only identifiers and can be renamed.
- The `default` value is used if an item doesn't appear in any group.
- These values mirror and extend vanilla enchantability logic for consistency and control.
- You can add your own material groups (e.g. `netherite-tool`) to support custom behavior.

---

## 🔁 Reloading

After making changes to this file, reload with:

```
/fabledenchants reload
```

---
