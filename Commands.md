# 🧾 Commands

FabledEnchants includes several built-in commands for managing, applying, and debugging enchantments. You can adjust these commands in:

```
plugins/FabledEnchants/commands.yml
```

---

## 📋 Command Reference

| Command                | Description                      | Args                   | Permission              | Sender       | Cooldown |
|------------------------|----------------------------------|------------------------|--------------------------|--------------|----------|
| `/enchants`            | Opens the main enchant interface | *(none)*               | *(none)*                 | Anyone       | 0        |
| `/enchants add`        | Enchants held item               | `<enchant> <level>`    | `fabledenchants.admin`   | Player only  | 0        |
| `/enchants remove`     | Removes all enchants             | *(none)*               | `fabledenchants.admin`   | Player only  | 0        |
| `/enchants reload`     | Reloads plugin configuration     | *(none)*               | `fabledenchants.admin`   | Anyone       | 0        |
| `/enchants graph`      | Graphs enchant probabilities     | `<material> <enchant>` | `fabledenchants.admin`   | Anyone       | 0        |
| `/enchants book`       | Gives a book of descriptions     | *(none)*               | `fabledenchants.admin`   | Player only  | 0        |

---

## 🧪 Example

```bash
/enchants add FireBurst 3
```
Adds the enchantment `FireBurst` at level 3 to the item you're holding.

---

## 🔁 Reloading

To apply changes after editing configs:

```
/enchants reload
```

---
