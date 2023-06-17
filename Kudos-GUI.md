## Introduction
This page presents the Kudos GUI with all available settings.

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| title | Sets title of the GUI. <br>**Possible values:** Any string, supports format codes <br>**Default value:** `&rKudos` | 
| slot | In this section, items can be edited that are displayed in the GUI. | 
| slot.[item-section-name] | Determines default name the item. Not editable. <br>**Possible values:** `true` `false` <br>**Default value:** `statistics` `help` 'top3' |
| slot.[item-section-name].item | Sets item. If the value `PLAYERHEAD` is set, the head from player is displayed. <br>**Possible values:** All available items are listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) |
| slot.[item-section-name].item-name | Sets name of the item. <br>**Possible values:** Any string, supports format codes |
| slot.[item-section-name].item-slot | Sets the slot where the items should be placed. <br>**Possible values:** 0 to 8 |
| slot.[item-section-name].lore | Set item lore. <br>**Possible values:** Any string, supports format codes, as list |
| slot.top3.not-assigned | Set placeholder text, if there isn't three players with Kudos registered. <br>**Possible values:** Any string, supports format codes, as list <br>**Default value:** `&eNot assigned` |

### Impressions
![Default Kudos GUI](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExMjQyODA3MzI4Y2JhZTI3MzIzYTI1ZDZkMjQxYjUyYWNlY2NiMWUxMCZlcD12MV9pbnRlcm5hbF9naWZzX2dpZklkJmN0PWc/ohLlAJdrAoHLpELVXw/giphy.gif)