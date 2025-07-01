# 🔐 Permissions

FabledEnchants uses permission nodes to manage access to admin commands, enchantment features, and individual enchantments.

---

## 🧾 Permission List

| Permission                                | Description                                                 | Default |
|-------------------------------------------|-------------------------------------------------------------|---------|
| `fabledenchants.admin`                    | Grants access to all admin-level commands                   | `op`    |
| `EnchantmentAPI.enchant`                  | Allows access to **all custom enchantments**                | `true`  |
| `EnchantmentAPI.enchant.<enchant>`        | Allows access to a **specific custom enchantment**          | `true`  |
| `EnchantmentAPI.enchant.vanilla`          | Allows access to **all vanilla enchantments**               | `true`  |
| `EnchantmentAPI.enchant.vanilla.<enchant>`| Allows access to a **specific vanilla enchantment**         | `true`  |

> 🔁 Replace `<enchant>` with the actual enchantment name, case-sensitive.

---

## 🔧 Admin Commands (`fabledenchants.admin`)

Grants permission to use:

- `/enchants add <enchant> <level>`
- `/enchants remove`
- `/enchants reload`
- `/enchants graph <material> <enchant>`
- `/enchants book`

---

## 🎮 Enchantment Access

To restrict or allow usage of specific enchantments:

- Allow all custom enchants:  
  `EnchantmentAPI.enchant`

- Allow only one enchant (e.g. `FireBurst`):  
  `EnchantmentAPI.enchant.FireBurst`

- Allow all vanilla enchants:  
  `EnchantmentAPI.enchant.vanilla`

- Allow only `SHARPNESS`:  
  `EnchantmentAPI.enchant.vanilla.SHARPNESS`

---

## 🧪 Example (LuckPerms)

```bash
/lp user Steve permission set EnchantmentAPI.enchant.FireBurst true
```

---

## 👤 Default Access

By default:
- Players have access to all enchantments.
- Admin commands are restricted to OPs or users with `fabledenchants.admin`.

---
