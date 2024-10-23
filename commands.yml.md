```yaml
enchants: 
  name: 'enchants'
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
add: 
  name: 'add'
  description: 'enchants held item'
  permission: 'fabledenchants.admin'
  args: '<enchants> <level>'
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
remove: 
  name: 'remove'
  description: 'removes enchants'
  permission: 'fabledenchants.admin'
  args: ''
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
reload: 
  name: 'reload'
  description: 'reloads the plugin'
  permission: 'fabledenchants.admin'
  args: ''
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
graph: 
  name: 'graph'
  description: 'graphs probabilities'
  permission: 'fabledenchants.admin'
  args: '<mat> <enchants>'
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
book: 
  name: 'book'
  description: 'detailed book'
  permission: 'fabledenchants.admin'
  args: ''
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
  messages: 
    success: '&2You have received a book with all enchantment details'
```