This page helps you to install and setup **Kudos** on your Minecraft server. 
<br>If you have any questions or issues, please consider to [contact me](https://github.com/Urbance/Kudos/wiki#questions-suggestions-issues)! 

## Requirements
- MySQL Database
- Java 17 or later
- Spigot server with 1.19.X

## Installation
- stop your server
- download the plugin Kudos.jar
- drag the Kudos.jar into your plugin folder
- start your server

## Setup 
The first thing to do is to set up the database:
- navigate to `/plugins/Kudos`
- enter your database credentials in the `mysql.yml` file
- restart your server

[Installation and Setup Video Tutorial](https://www.youtube.com/watch?v=hmIXCLzd1JQ)

## Commands and Permissions
| Command | Permission | Description |
| ------------- | ------------- | ------------- |
| <b>👥 Player  | kudos.* | bypass permission |
| kudo [player]  | kudos.award  | Award a player a Kudo | 
| kudos  | kudos.gui  | Open GUI  |
| kudos [player]  | kudos.show  | Displays the Kudos from a player |
| ⠀| | |
| <b>⚙️ Administrator  | kudmin | bypass permission |
| kudmin | | Show plugin version |
| kudmin help  | | Show help page |
| kudmin add [kudos/assigned_kudos] [player] [amount] | | Add Kudos for a player |
| kudmin remove [kudos/assigned_kudos] [player] [amount] | | Remove Kudos from a player |
| kudmin set [kudos/assigned_kudos] [player] [value] | | Set Kudos for a player |
| kudmin clear [kudos/assigned_kudos] [player] | | Clear all Kudos from a player |
| kudmin clearall [player] | | Clear all Kudos and assigned Kudos from a player |
| kudmin reload | | Reload plugin files |

## Placeholders
The table shows all available placeholders for Kudos V2. 
<br>Some placeholders can be used with [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).
| Placeholder | Description |
| ------------- | ------------- |
| %kudos_player_name% | Shows own username. <br>**Support PAPI:** `true` | 
| %kudos_player_kudos% | Shows the received Kudos. <br>**Support PAPI:** `true` | 
| %kudos_player_assigned_kudos% | Shows assigned Kudos. <br>**Support PAPI:** `true` | 
| %kudos_targetplayer_name% | Shows username of the target player. <br>**Support PAPI:** `false` | 
| %kudos_targetplayer_kudos% | Shows Kudos of the target player. <br>**Support PAPI:** `false` | 
| %kudos_cooldown% | Shows when you are allowed to send a kudo again. <br>**Support PAPI:** `false` | 
| %kudos_top1_kudos% | Shows the player with the most Kudos. <br>**Support PAPI:** `true` | 
| %kudos_top2_kudos% | Shows the player with the second most Kudos. <br>**Support PAPI:** `true` | 
| %kudos_top3_kudos% | Shows the player with the third most Kudos. <br>**Support PAPI:** `true` | 
