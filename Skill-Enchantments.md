## Overview
Skill enchantments let you tap into the [Fabled editor](https://fabled.magemonkey.studio) for making skills and turn those skills into enchantments placed on items. 

## Creating a Skill Enchantment
Once you have the skills created and added to ProSkillAPI via the normal process for ProSkillAPI, you just need to open up the folder at:  
  
**`plugins/EnchantmentAPI/enchant/skill`**
  
Then you need to create a new .yml file named after what you want the enchantment to be named, and add this line to the file:   
  
**`skill: <your_skill_name>`**  
  
Just replace **`<your_skill_name>`** with whatever the name of your skill is. Once that is saved, start up the server and it should now exist within your server. Look back at the .yml file and it should now have all of the enchantment settings you can now customize. 
## Triggering Enchantments
## Triggers and Activation

| Trigger   | Activation           |
|-----------|----------------------|
| Cast      | Upon right click      |
| Initialize| Upon equipping the item |
| Cleanup   | Upon unequipping the item |
| Other     | All other triggers happen normally |
