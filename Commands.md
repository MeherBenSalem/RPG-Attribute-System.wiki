## 🎮 Commands for Managing Player Attributes, XP, and Levels

Below are the commands to tweak player attributes, experience points (XP), and levels. 

**📌 Note**: If you don’t specify a player, the command will apply to *you* by default! 🚀

## 📋 Commands

### `/motp add level [player] [amount]` 🌟
- **Description**: Boosts a player’s level by the specified amount.  
- **Usage**: `/motp add level [player] [amount]`  
  - `[player]`: The target player’s name. 👤  
  - `[amount]`: Number of levels to add. 🔢  
- **Example**: `/motp add level Steve 5`  
  *Adds 5 levels to "Steve".* 🎉  

### `/motp add attributes [attribute_Id] [count] [player]` 💪
- **Description**: Pumps up a specific attribute for a player using its ID.  
- **Usage**: `/motp add attributes [attribute_Id] [count] [player]`  
  - `[attribute_Id]`: The attribute’s ID 1-10. 🛠️  
  - `[count]`: Points to add to the attribute. ➕  
  - `[player]`: The target player’s name. 👤  
- **Example**: `/motp add attributes generic.max_health 10 Steve`  
  *Increases "Steve’s" max health by 10 points.* ❤️  

### `/motp add xp [amount] [player]` ✨
- **Description**: Grants extra experience points (XP) to a player.  
- **Usage**: `/motp add xp [amount] [player]`  
  - `[amount]`: Amount of XP to add. 🔮  
  - `[player]`: The target player’s name. 👤  
- **Example**: `/motp add xp 100 Steve`  
  *Adds 100 XP to "Steve".* 🌠  

### `/motp set xp [amount] [player]` ⚙️
- **Description**: Sets a player’s XP to an exact value.  
- **Usage**: `/motp set xp [amount] [player]`  
  - `[amount]`: The specific XP value to set. 🔧  
  - `[player]`: The target player’s name. 👤  
- **Example**: `/motp set xp 500 Steve`  
  *Sets "Steve’s" XP to 500.* 🎯  

### `/motp reset [player]` 🗑️
- **Description**: Wipes a player’s levels, attributes, and XP back to default.  
- **Usage**: `/motp reset [player]`  
  - `[player]`: The target player’s name. 👤  
- **Example**: `/motp reset Steve`  
  *Resets "Steve" to their starting state.* 🔄  