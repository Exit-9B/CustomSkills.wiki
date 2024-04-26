Depending on how you want your custom skills to look and behave, you may need to create a number of designated Forms in order to take advantage of the appropriate framework features. Each of the items listed below is **optional**, so it is also technically possible to create a functioning custom skill without any of them. When you are done with these, you may move on to [[Showing the Skills Menu]].

# Global Variables
Global variables can be named however you like. They are designated in the config in the format `MyMod.esp|AAAAAA` with the name of the mod plugin and the load order independent FormID.

## Perk Points
JSON key: `perkPoints` under the root object

If you wish for your custom skills to use a dedicated source of perk points separate from the player's normal perk points, create a global variable for storing them. Note that if you are planning to display multiple skills in the same menu, you can only specify one source of perk points for the entire group.

## Skill Level
JSON key: `level` under any member of `skills` array

This variable holds the level of the skill and is displayed in the bottom of the skills menu and in the bottom bar of crafting menus. Omitting the Skill Level global would cause the skill to appear similar to the vanilla Beast skills. This variable is also read and modified by the built-in leveling mechanics.

## Skill Ratio
JSON key: `ratio` under any member of `skills` array

This variable holds a value between 0 and 1 that stores the amount of XP progress to the next level up. The value dictates the skill progress bar that shows at the bottom of the skills screen and in the bottom bar of crafting menus. This variable is also read and modified by the built-in leveling mechanics.

## Legendary Counter
JSON key: `legendary` under any member of `skills` array

This variable is used to store the number of times a skill is made Legendary (reset from 100). Provide this variable if it should be possible to make the skill Legendary. The framework will increment it each time the player chooses to make it Legendary.

## Color
JSON key: `color` under any member of `skills` array

This variable holds an RGB color for the skill name in the menu. The color values used by the vanilla skills are `0xFFFFFF` (white), `0xFF0000` (red), and `0x189515` (green).

# Keywords

## Skill Advance
Keyword of the form `CustomSkillAdvance_MySkill`, where `MySkill` is the unique ID of a custom skill. This keyword can be used in conjunction with the Perk Entry Point "Modify Skill Use", along with the `EPModSkillUsage_AdvanceObjectHasKeyword` condition function, in order to modify the leveling speed of the skill. This substitutes for the `EPModSkillUsage_IsAdvanceSkill` function used for normal skills.

## Skill Book
Keyword of the form `CustomSkillBook_MySkill` where `MySkill` is the unique ID of a custom skill. When this keyword is attached to a book, reading the book for the first time levels up the custom skill.

## Skill Workbench
Keyword of the form `CustomSkillWorkbench_MySkill` where `MySkill` is the unique ID of a custom skill. When this keyword is attached to a Constructible Object workbench, crafting items at the workbench provides XP for the custom skill.
