# ⚙️ Configuration Guide

This page explains all available settings in `config.yml` for FabledEnchants.

Located at:  
```
plugins/FabledEnchants/config.yml
```

---

## 📄 Settings Reference

### `max-enchantments`
```yaml
max-enchantments: 3
```
The maximum number of enchantments a player can receive from an **enchantment table**.

---

### `max-merged-enchantments`
```yaml
max-merged-enchantments: 5
```
The maximum number of enchantments allowed on a single item after **anvil merging**.

---

### `colored-names-in-anvils`
```yaml
colored-names-in-anvils: true
```
Whether players can use `§` color codes when renaming items in an anvil.

---

### `non-enchantables`
```yaml
non-enchantables: true
```
If enabled, normally non-enchantable items (like blaze rods) can be enchanted.  
They will appear as enchanted books when placed in a table.

---

### `global-anvil-level`
```yaml
global-anvil-level: 0
```
Maximum level for all enchantments when combined via anvil.  
If `0`, the individual enchantment's own `max-level` is used.

---

### `custom-fishing`
```yaml
custom-fishing: true
```
Enables the ability for players to fish up items with **custom enchantments**.

---

### `fishing-enchanting-level`
```yaml
fishing-enchanting-level: 30
```
Defines the level used when randomly applying enchantments to fished items.  
Only applies if `custom-fishing` is enabled.

---

### `skill-mana`
```yaml
skill-mana: true
```
If enabled, skill-based enchantments consume **Fabled mana**.  
If the player lacks mana, the skill fails to cast.

---

### `skill-cooldown`
```yaml
skill-cooldown: true
```
Overrides FabledEnchants’ internal cooldown with the **original cooldown of the Fabled skill**.

---

## 🔁 Reloading Config

After making changes, reload the plugin with:

```
/fabledenchants reload
```

> You do **not** need to restart the server.

---
