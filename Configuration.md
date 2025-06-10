![mod](https://media.forgecdn.net/attachments/description/1079687/description_c2f00487-e8d5-410d-bd7f-cf954ae02257.png)

Version MOTP : 1.7.0+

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

Descriptions:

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

📈 Leveling Scale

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

Descriptions:

- **`levels_scale_interval`**: Custom VP scaling for different level ranges.  
  _Example: Levels 0–50 scale with a 1.1 multiplier, 51–100 with a 1.05 multiplier, etc._

- **`levels_scale_default`**: Default scaling multiplier used if no specific range is matched.

- **`first_level_vp`**: Number of Valor Points required to reach level 1.

---

🖥️ HUD Overlay

```toml
["HUD Overlay"]
show_vp_inaction_bar = true
display_level_overlay = true
display_vp_overlay = true
display_points_overlay = true
global_stats_ui_color = "§6"
```

Descriptions:

- **`show_vp_inaction_bar`**: Whether to show Valor Points amount gained in the action bar.

- **`display_level_overlay`**: Whether to display the player's level on the screen overlay.

- **`display_vp_overlay`**: Whether to display the player's VP on the screen overlay.

- **`display_points_overlay`**: Whether to display the unspent ability/stat points in the overlay.

- **`global_stats_ui_color`**: The color code for the HUD text. (Minecraft color codes, e.g., `§6` = gold)

## 🎁 Rewards "levelup_rewards.json"

```json
{
  "enabled": true,
  "rewards": [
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
  ],
  "random_rewards_level": 31.0,
  "random_rewards": [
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
}
```

Descriptions:

- **`enabled`**: Whether the reward system is enabled.  
  _Set to `true` to enable the rewards system, `false` to disable._

- **`rewards`**: List of rewards given when a player reaches specific levels.  
  _Each item defines a level and what item is given at that level._

- **`random_rewards`**: List of random events or rewards that can be given at certain chances.  
  _Set the chance for each item, and it will randomly be given when the conditions are met._

- **`random_rewards_level`**: The level at which players start getting random rewards.  
  _Players will begin receiving random rewards starting from this level._

---

Notes:

- Use **Minecraft commands** like `give` to assign items to players.
- You can adjust item quantities, levels, and chances to match your gameplay style.


## ⚙️ Items Settings "items_lock.json"

```json
{
  "enabled": true,
  "show_tooltip": true
}
```

Descriptions:

- **`enabled`**: Whether the item lock system is enabled or not.  
  _Set to `true` to enable the lock, `false` to disable._

- **`show_tooltip`**: Whether to show tooltips when hovering over items in the game.  
  _Set to `true` to display tooltips, `false` to hide them._

---

```json
{
  "items_list": [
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
}
```

Descriptions:

# Items List Description

**`items_list`**: A list of items that are associated with certain attributes and level requirements. This can be used for everything, including placing/breaking blocks, mining without the required strength, wearing armor, and almost every single event. If you place a block, you won't be able to mine or place it without the required attribute. If you equip a weapon or tool, you can't use it without the required attribute. If you equip armor, you can't wear it without the required attribute.  
  _Each item entry follows the format of `[item]ITEM_NAME[itemEnd][attribute]ATTRIBUTE_VALUE[attributeEnd][level]LEVEL_REQUIRED[levelEnd]`._

---

Notes:

- Each item can have a defined **level requirement** to be used in the game.
- You can add custom items and adjust attributes and level requirements according to your needs

## 🌍 Dimensions Settings "droprate.json"

```json
{
  "dimensions_drop_rates": [
    "minecraft:overworld/1",
    "minecraft:the_nether/1.5",
    "minecraft:the_end/2"
  ],
  "default_vp_rates": 1.0
}
```

**Descriptions**

- **`dimensions_drop_rates`**:  
  The drop rates of VP for each dimension.  
  _Adjust the value for each dimension to set custom VP drop rates._
- **`default_vp_rates`**: Default VP gained on mob death in every dimension

🛡️ **Bosses Drop Rates**

Configure the drop rates for **Leveling Orbs** from bosses.

```json
{
  "bosses_list": [
    "minecraft:wither",
    "minecraft:ender_dragon"
  ],
  "min_drop_rate": 1.0,
  "max_drop_rate": 3.0
}
```

- **`bosses_list`**: List of mobs which will drop a level up tome on death.
- **`min_drop_rate`**: Min amount of level up tomes to drop on bosses death.
- **`max_drop_rate`**: Max amount of level up tomes to drop on bosses death.

## ⚙️ **Attributes Configuration File** "attributes_config.toml"

```toml
["General Settings"]
        init_val_starting_level = 1.0

["Attribute 1-10"]
	display_name = "Vitality : "
	cmd_to_exc = ["/attribute @p generic.max_health base set"]
	on_level_event = ["/effect give @p minecraft:instant_health 2 3"]
	tip_to_display = "§7Represents your overall durability. §7More health means you can survive longer in battle"
	init_val_attribute_one = 20.0
	max_level = 100.0
	base_value_per_point = 1.0
	lock = false
```
**Descriptions**

- **`init_val_starting_level `**:  
  This defines the starting level for each player.

**Per Attribute Settings**

Each attribute section (e.g., "Attribute 1", "Attribute 2", etc.) has several key fields that define its behavior and mechanics in the game. Below is an explanation of each field:

---

1. **`display_name`**
The name displayed for the attribute in the game interface. This is what players see when they view the attribute.

- **Example**: 
    - `"Vitality : "` is the title that players see for the Vitality attribute.

---

2. **`cmd_to_exc`**
The command executed when the attribute is modified. This affects gameplay mechanics such as increasing health, attack damage, or movement speed.

- **Example**:
    - `"/attribute @p generic.max_health base set"` increases the player's maximum health.
    - this command is executed MULTIPLE TIMES on different event like joining a world/teleport/die/level up/...

**`cmd_to_exc` with Parameters**

In some cases, if the attribute command involves a parameter, it can override the default base value at level-up. This allows for more dynamic and customizable attribute effects.

- **Example:**
  ```toml
  cmd_to_exc = ["/attribute @p generic.armor base set [param(0.1)]"]

In the above example, the `param(0.1)` represents a dynamic value that will replace the default base value for the `armor` attribute. The actual effect of this parameter will depend on the specific logic and value passed in the configuration, making it more flexible than using a static base value.

How It Works:

- If the parameter is defined (e.g., `param(0.1)`), it will **ignore** the default base value and apply the custom value provided by the parameter.
  
- The parameter allows the attribute's value to **scale** or **change** based on the logic you define, enabling more complex gameplay mechanics.

Example: Combining Multiple Attributes in cmd_to_exc

```toml
    # Multiple attributes combined in one section
    cmd_to_exc = [
        "/attribute @p generic.max_health base set [param(0.1)]",  # Vitality attribute
        "/attribute @p generic.attack_damage base set [param(0.2)]",  # Attack Power attribute
        "/attribute @p generic.movement_speed base set [param(0.05)]"  # Agility attribute
    ]
```
How It Works:

- **cmd_to_exc**: Each command applies to a specific attribute, such as:
    - `generic.max_health` (for Vitality)
    - `generic.attack_damage` (for Attack Power)
    - `generic.movement_speed` (for Agility)

- Each attribute is handled by its own command, and the `[param(...)]` allows you to dynamically adjust the value for each attribute based on your configuration.

- All the commands are grouped together in the `cmd_to_exc` list, so they are executed as part of a single configuration block.

---

3. **`on_level_event`**
Defines any event that triggers when the attribute level increases. This could be a special effect, status effect, or other gameplay bonuses triggered by leveling up the attribute.

- **Example**:
    - `"/effect give @p minecraft:instant_health 2 3"` grants the player instant health when the "Vitality" attribute increases.
    - this command is executed only ONCE when you level up the attribute

---

4. **`tip_to_display`**
A description shown to the player that explains the purpose of the attribute. It provides useful information about how the attribute impacts gameplay.

- **Example**:
    - `"§7Represents your overall durability. §7More health means you can survive longer in battle"` explains how the "Vitality" attribute affects the player's health.

---

5. **`init_val_attribute_one` (or 2, 3, etc.)**
The initial value of the attribute at level 1. It represents the starting point of the attribute's effect.

- **Example**:
    - For "Vitality", `init_val_attribute_one = 20.0` means the player starts with 20 health points.

---

6. **`max_level`**
The maximum level the attribute can reach. This defines the upper limit for how much the attribute can be leveled up.

- **Example**:
    - `max_level = 100.0` means the attribute can be leveled up to a maximum of 100.

---

7. **`base_value_per_point`**
The amount by which the attribute increases with each level-up. This controls how much the attribute's effect grows with each level.

- **Example**:
    - `base_value_per_point = 1.0` means that each level increases the attribute by 1 unit.

---

8. **`lock`**
This field locks the attribute, preventing it from being modified or leveled up. If set to `true`, the attribute is locked and cannot be changed. If set to `false`, the attribute can be leveled up and modified.

- **Example**:
    - `lock = false` means the attribute can be leveled up and modified.

## ⚙️ **Attributes Display Configuration File** "attribute_display_config.toml"

![StatsHUD](https://media.forgecdn.net/attachments/description/1079687/description_00820a1e-2f95-44b8-bfe5-e8e347cf9c12.png)

**Attribute 1-15 Configuration**

1. **enable**
- **Description**: This boolean field determines whether the attribute is gonna be shown in the stats HUD or not.
- **Example**: `enable = true` means the attribute is shown and will be displayed to the player in the stats HUD.

2. **display_name**
- **Description**: Defines how the attribute will appear when displayed to the player, including any styling using formatting codes (e.g., `§f` for white, `§6` for gold).
- **Example**: `display_name = "§fHealth : §6"` displays the attribute as “Health” in white text, followed by the value in gold.

3. **attribute_namespace**
- **Description**: Specifies the namespace or mod where the attribute belongs.
- **Example**: `attribute_namespace = "minecraft"` indicates that this attribute belongs to the vanilla Minecraft system.

4. **attribute_name**
- **Description**: The actual attribute being modified. This specifies the gameplay mechanic that the attribute affects.
- **Example**: `attribute_name = "generic.max_health"` refers to the player’s maximum health.

5. **display_modifier**
- **Description**: A multiplier that adjusts how the attribute’s value is displayed when the player hovers over it. 
- **Example**: `display_modifier = 1.0` means the value is shown as it is, without modification. If it were `2.0`, the displayed health would be doubled.
