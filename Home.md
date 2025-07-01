# 🧪 Converting Fabled Skills to Fabled Enchants

FabledEnchants allows you to wrap existing **Fabled** plugin skills into custom enchantments. These enchantments can be applied to tools, armor, or weapons and trigger your skill when used.

---

## 📦 Requirements

- `Fabled` plugin installed  
- `FabledEnchants` plugin installed  
- A skill defined in:  
  ```
  /plugins/Fabled/skills/YourSkill.yml
  ```

---

## 📝 Step 1: Create a Skill Enchantment File

Navigate to:  
```
/plugins/FabledEnchants/enchants/skill/
```

Create a new file (e.g. `FireBurst.yml`) and enter:

```yaml
skill: FireBurst
```

This binds the Fabled skill `FireBurst` as an enchantment named `FireBurst`.

---

## ⚔️ Step 2: Add the Enchantment to an Item

Apply the enchantment via commands, shop, or item config. The lore must match the format used by FabledEnchants:

```yaml
display: "Flaming Blade"
material: DIAMOND_SWORD
lore:
  - "&cFireBurst I"
```

> ✅ The name must exactly match the enchantment file (`FireBurst`)  
> 🎨 Lore uses color codes (`&c`) and Roman numerals (`I`, `II`, etc.)

---

## 🖱️ Skill Activation Behavior

- **Right-click (default)** = triggers `SkillShot`
- **Right-click an entity** = triggers `TargetSkill`
- **Equip/Unequip** = triggers `PassiveSkill`

---

## ⚙️ Optional: Customize Behavior

In the same `.yml` file, you can customize how the skill is triggered:

```yaml
effect:
  skill: FireBurst
  right-click: true  # Set false for left-click activation
```

---

## 🧠 Notes

- Cooldowns and mana cost follow Fabled settings  
- Multiple enchantments on gear are supported  
- FabledEnchants will skip loading if Fabled is missing  

---
