# ⚔️ Enchantment Groups & Conflicts

FabledEnchants supports enchantment conflict logic through the `group` setting found inside each enchantment’s configuration file. Groups are used to prevent mutually exclusive enchantments from being applied to the same item.

---

## 📁 Where to Find the Group Setting

The `group` setting is located in each custom enchantment file:

```
plugins/FabledEnchants/enchants/custom/<enchant>.yml
```

You will see a section like this after the file is auto-generated:

```yaml
group: 'Default'
```

You can change this to any group name to define conflict behavior.

---

## 🔖 What Is a Group?

Each enchantment can specify a `group` value:

```yaml
group: "Fire"
```

Enchantments that share the same group **cannot be combined or rolled** on the same item. This works similarly to how vanilla enchantments like `Smite` and `Sharpness` are mutually exclusive.

---

## 🚫 Conflict Behavior

- **Enchanting Table & Fishing**: If one enchantment from a group is already on the item, others from that group will not be added.
- **Anvils**: You cannot merge two items with conflicting enchantments from the same group.
- **Commands**: You can still bypass group rules using admin commands (`/enchants add`), but this is not recommended in normal gameplay.

---

## 🧪 Example

```yaml
name: 'Fireburst'
description: 'Unleashes a fiery explosion'
group: 'Fire'
```

```yaml
name: 'FlameAura'
description: 'Surrounds you with fire'
group: 'Fire'
```

Because both are in the `"Fire"` group, they **cannot** be obtained together on the same item.

---

## 🎯 Default Behavior

If you don’t assign a group, the enchantment will use:

```yaml
group: 'Default'
```

Enchantments in the `"Default"` group do **not** conflict with anything. Use this only when the enchantment should always be compatible with others.

---

## 💡 Use Cases

| Group        | Example Enchantments               | Purpose                              |
|--------------|------------------------------------|--------------------------------------|
| `Fire`       | Fireburst, FlameAura               | Prevent multiple fire passives       |
| `Weapon`     | Lifesteal, Execute, CritStrike     | Only one damage-style enchantment    |
| `Defense`    | Thorns, Reflect, AbsorbShield      | Only one armor passive effect        |
| `Movement`   | SpeedBoost, Jump, Leap             | Avoid stacking movement buffs        |

---

## ✅ Best Practices

- Use **group names** that describe the enchantment’s type or category.
- Be consistent in naming (e.g., avoid mixing `"Weapon"` and `"weapon"`).
- Avoid placing unrelated enchantments in the same group.
- Only use `"Default"` if you want no conflict logic.

---

## 🔁 Recap

- The `group` field is found inside each enchantment’s `.yml` file.
- One enchantment per group can exist on a single item.
- Grouping enchantments improves **balance** and **build clarity**.

---
