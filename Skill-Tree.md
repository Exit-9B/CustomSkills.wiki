In order to start putting perks in the skill tree, the first thing you need is perks. Create your perks in the Creation Kit as you normally would, and note down the FormIDs. For multi-rank perk nodes, you only need the FormID of the first perk.

# Configuration
The nodes in the skill tree are defined in the JSON config, using the following form:
```json
{
  "skills": [
    {
      "nodes": [
        {
          "id": "perk01",
          "perk": "myskill.esp|12C8",
          "x": 1.5,
          "y": 0,
          "links": [ "perk02" ]
        },
        {
          "id": "perk02",
          "perk": "myskill.esp|12C9",
          "x": 1.5,
          "y": 1,
          "links": [ "perk03_0", "perk03_1" ]
        },
        {
          "id": "perk03_0",
          "perk": "myskill.esp|12CA",
          "x": 1.5,
          "y": 2
        },
        {
          "id": "perk03_1",
          "perk": "myskill.esp|12CB",
          "x": 0.5,
          "y": 2
        }
      ]
    }
  ]
}
```
Each node has these fields:
* `id` is an optional ID for referencing the node in links
* `perk` is a perk designation like `mymod.esp|AAAAAA` with the name of the mod and the load order independent FormID.
* `x` is the horizontal position of the node, where the positive direction is left.
* `y` is the vertical position of the node, where the positive direction is up.
* `links` is an array of nodes that the node links to, identified either by ID or index. Indexes are 1-based, meaning the first node you define is 1, and so on.

# Tweaking Star Positions
In order to get all your nodes at the correct coordinates, you need to be able to see how they look in-game while editing them. If you have [Custom Console](https://www.nexusmods.com/skyrimspecialedition/mods/113094) installed, you can quickly reload custom skill configurations by entering `csf reload` in the console. This makes it possible to iterate quickly by editing the node positions, reloading the config, and reopening the skills menu (for which you enter `csf showstatsmenu myskill`).