
# ⚙️ Configuration Files

This file contains all the configurable settings for the MOTP mod. Each section is explained below.

---

## 🔧 Global Settings "main_config.toml"

```toml
["Global Settings"]
level_per_orb = 1.0
vp_diminishing_factor = 20.0
points_per_level = 1.0
use_vanilla_xp = false
on_death_reset = false
max_player_level = 500.0
```

### Descriptions:

- **`level_per_orb`**: The amount of levels granted when using the Orb of Leveling.  
  _Example: `2.0` = each orb gives 2 levels._

- **`vp_diminishing_factor`**: Reduces bonus Valor Points (VP) per level.  
  _Higher value = less bonus VP at higher levels._

- **`points_per_level`**: Stat/ability points earned each time a player levels up.  
  _Set this value to adjust stat progression._

- **`use_vanilla_xp`**: If true, Minecraft's default XP system will be used. If false, MOTP's custom VP system will apply.  
  _Set to `false` to use the VP system._

- **`on_death_reset`**: Whether a player's level resets upon death.  
  _Set to `true` to reset level, `false` to keep the level on death._

- **`max_player_level`**: Maximum level a player can reach.  
  _This caps the level a player can achieve._

---

## 📈 Leveling Scale

```toml
["Leveling Scale"]
levels_scale_interval = [
    "[range]0-50[rangeEnd][scale]1.1[scaleEnd]", 
    "[range]51-100[rangeEnd][scale]1.05[scaleEnd]", 
    "[range]101-200[rangeEnd][scale]1.01[scaleEnd]", 
    "[range]201-500[rangeEnd][scale]1.001[scaleEnd]"
]
levels_scale_default = 1.001
first_level_vp = 90.0
```

### Descriptions:

- **`levels_scale_interval`**: Custom VP scaling for different level ranges.  
  _Example: Levels 0–50 scale with a 1.1 multiplier, 51–100 with a 1.05 multiplier, etc._

- **`levels_scale_default`**: Default scaling multiplier used if no specific range is matched.

- **`first_level_vp`**: Number of Valor Points required to reach level 1.

---

## 🖥️ HUD Overlay

```toml
["HUD Overlay"]
show_vp_inaction_bar = true
display_level_overlay = true
display_vp_overlay = true
display_points_overlay = true
global_stats_ui_color = "§6"
```

### Descriptions:

- **`show_vp_inaction_bar`**: Whether to show Valor Points amount gained in the action bar.

- **`display_level_overlay`**: Whether to display the player's level on the screen overlay.

- **`display_vp_overlay`**: Whether to display the player's VP on the screen overlay.

- **`display_points_overlay`**: Whether to display the unspent ability/stat points in the overlay.

- **`global_stats_ui_color`**: The color code for the HUD text. (Minecraft color codes, e.g., `§6` = gold)

## 🎁 Rewards "levelup_events.toml"

```toml
["Rewards"]

# Enable or disable the reward system.
enable = true

# List of level-up rewards for each level.
# Each entry defines a reward that is given when a player reaches a specific level.
events_list = [
    "[level]1[levelEnd]give @p minecraft:coal 16", 
    "[level]2[levelEnd]give @p minecraft:iron_axe 1", 
    "[level]3[levelEnd]give @p minecraft:iron_ingot 16", 
    "[level]4[levelEnd]give @p minecraft:iron_pickaxe 1", 
    "[level]5[levelEnd]give @p minecraft:redstone 16", 
    "[level]6[levelEnd]give @p minecraft:gold_ingot 6", 
    "[level]7[levelEnd]give @p minecraft:diamond 2", 
    "[level]8[levelEnd]give @p minecraft:diamond 3", 
    "[level]9[levelEnd]give @p minecraft:lapis_lazuli 32", 
    "[level]10[levelEnd]give @p minecraft:golden_apple 2", 
    "[level]11[levelEnd]give @p minecraft:gold_ingot 16", 
    "[level]12[levelEnd]give @p minecraft:diamond 2", 
    "[level]13[levelEnd]give @p minecraft:emerald 16", 
    "[level]14[levelEnd]give @p minecraft:diamond 2", 
    "[level]15[levelEnd]give @p minecraft:diamond_axe 1", 
    "[level]16[levelEnd]give @p minecraft:enchanted_golden_apple 1", 
    "[level]17[levelEnd]give @p minecraft:redstone_block 3", 
    "[level]18[levelEnd]give @p minecraft:iron_block 5", 
    "[level]19[levelEnd]give @p minecraft:gold_block 3", 
    "[level]20[levelEnd]give @p minecraft:diamond_chestplate 1", 
    "[level]21[levelEnd]give @p minecraft:diamond_helmet 1", 
    "[level]22[levelEnd]give @p minecraft:diamond_boots 1", 
    "[level]23[levelEnd]give @p minecraft:diamond_leggings 1", 
    "[level]24[levelEnd]give @p minecraft:diamond_pickaxe 1", 
    "[level]25[levelEnd]give @p minecraft:totem_of_undying 1", 
    "[level]26[levelEnd]give @p minecraft:ancient_debris 2", 
    "[level]27[levelEnd]give @p minecraft:diamond 32", 
    "[level]30[levelEnd]give @p minecraft:ancient_debris 4", 
    "[level]100[levelEnd]give @p memory_of_the_past:level_100_trophy_reward 1", 
    "[level]200[levelEnd]give @p memory_of_the_past:level_200_trophy_reward 1"
]

# List of random events and loot given at certain chance percentages.
random_events_list_table = [
    "[chance]2[chanceEnd]give @p minecraft:netherite_sword 1", 
    "[chance]2[chanceEnd]give @p minecraft:netherite_pickaxe 1", 
    "[chance]20[chanceEnd]give @p minecraft:enchanted_golden_apple 2", 
    "[chance]5[chanceEnd]give @p minecraft:elytra 1", 
    "[chance]25[chanceEnd]give @p minecraft:diamond_block 3", 
    "[chance]10[chanceEnd]give @p minecraft:totem_of_undying 1", 
    "[chance]5[chanceEnd]give @p minecraft:netherite_ingot 1", 
    "[chance]5[chanceEnd]give @p minecraft:trident 1", 
    "[chance]1[chanceEnd]give @p minecraft:beacon 1", 
    "[chance]20[chanceEnd]give @p minecraft:golden_apple 5", 
    "[chance]35[chanceEnd]give @p minecraft:golden_carrot 16", 
    "[chance]2[chanceEnd]give @p minecraft:netherite_axe 1"
]

# The level where players start getting random rewards.
random_loot_table_level = 31.0
```

### Descriptions:

- **`enable`**: Whether the reward system is enabled.  
  _Set to `true` to enable the rewards system, `false` to disable._

- **`events_list`**: List of rewards given when a player reaches specific levels.  
  _Each item defines a level and what item is given at that level._

- **`random_events_list_table`**: List of random events or rewards that can be given at certain chances.  
  _Set the chance for each item, and it will randomly be given when the conditions are met._

- **`random_loot_table_level`**: The level at which players start getting random rewards.  
  _Players will begin receiving random rewards starting from this level._

---

### Notes:

- Use **Minecraft commands** like `give` to assign items to players.
- You can adjust item quantities, levels, and chances to match your gameplay style.


## ⚙️ Items Settings

```toml
["General"]

# Enable or disable the general functionality of the item locking system.
enabled = true

# Show tooltips for items in the game.
show_tooltip = true
```

### Descriptions:

- **`enabled`**: Whether the item lock system is enabled or not.  
  _Set to `true` to enable the lock, `false` to disable._

- **`show_tooltip`**: Whether to show tooltips when hovering over items in the game.  
  _Set to `true` to display tooltips, `false` to hide them._

---

```toml
["Items Settings"]

# List of items with their associated attributes and required level to use them.
Items_list = [
    "[item]minecraft:diamond_sword[itemEnd][attribute]2[attributeEnd][level]10[levelEnd]", 
    "[item]minecraft:diamond_pickaxe[itemEnd][attribute]2[attributeEnd][level]10[levelEnd]", 
    "[item]minecraft:diamond_axe[itemEnd][attribute]2[attributeEnd][level]10[levelEnd]", 
    "[item]minecraft:diamond_shovel[itemEnd][attribute]2[attributeEnd][level]10[levelEnd]", 
    "[item]minecraft:diamond_hoe[itemEnd][attribute]2[attributeEnd][level]10[levelEnd]", 
    "[item]minecraft:netherite_sword[itemEnd][attribute]2[attributeEnd][level]20[levelEnd]", 
    "[item]minecraft:netherite_pickaxe[itemEnd][attribute]2[attributeEnd][level]20[levelEnd]", 
    "[item]minecraft:netherite_axe[itemEnd][attribute]2[attributeEnd][level]20[levelEnd]", 
    "[item]minecraft:netherite_shovel[itemEnd][attribute]2[attributeEnd][level]20[levelEnd]", 
    "[item]minecraft:netherite_hoe[itemEnd][attribute]2[attributeEnd][level]20[levelEnd]"
]
```

### Descriptions:

- **`Items_list`**: A list of items that are associated with certain attributes and level requirements.  
  _Each item entry follows the format of `[item]ITEM_NAME[itemEnd][attribute]ATTRIBUTE_VALUE[attributeEnd][level]LEVEL_REQUIRED[levelEnd]`._

---

### Notes:

- Each item can have a defined **level requirement** to be used in the game.
- You can add custom items and adjust attributes and level requirements according to your needs.
