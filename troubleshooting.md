# 🛠 Troubleshooting

Having problems with FabledEnchants? Check the solutions below.

---

## ❌ Enchant not appearing after adding YAML file

- ✅ Make sure the file is inside:
  ```
  plugins/FabledEnchants/enchants/custom/
  ```
- ✅ Ensure you added `skill: YourSkillName` before restarting
- 🔁 You **must restart the server** — changes won't load otherwise

---

## ⚠ Enchantment isn’t triggering

- Check if the skill file exists in:
  ```
  plugins/Fabled/dynamic/skill/
  ```
- Ensure the enchant file references the correct `skill: Name`
- Confirm `enabled: 'true'` is set

---

## 🔒 Enchantment doesn’t show on items

- Check that the item is included under `natural-items` or `anvil-items`
- If the lists are empty, the enchantment won't be obtainable through gameplay unless added via command

---

## 💬 Command doesn’t work

- Confirm you are using:
  ```
  /enchants add <enchant> <level>
  ```
- You must have the correct permissions (e.g. `fabledenchants.admin`)

---

## 🧪 My custom Java enchant won’t register

- Ensure your plugin depends on `FabledEnchants`
- You must register your enchant in `onEnable()`:
  ```java
  EnchantmentAPI.registerCustomEnchantment(new YourEnchant());
  ```

---

## 📄 The enchant file is blank or incomplete

- This means you restarted the server **before** adding the `skill:` line
- Add `skill: YourSkillName` and restart the server again

---

If you're still having trouble, make sure to:
- Check the console for errors
- Validate your YAML formatting (use tools like [yamlchecker.com](https://yamlchecker.com/))

---
