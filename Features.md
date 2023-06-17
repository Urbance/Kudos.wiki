## Introduction
This page presents all available features including their setting options in `config.yml`.

## general
General plugin settings.

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| update-notification | Notifies about a new update via console. <br>**Possible values:** `true` `false` <br>**Default value:** `true` | 
| prefix | Sets global plugin prefix. <br>**Possible values:** Any string, supports format codes <br>**Default value:** `&7» &eKudos&7: ` | 
| use-SQL | Determines whether data should be stored on a database server. <br>**Possible values:** `true` `false` <br>**Default value:** `false` | 

## kudo-award
General settings for kudo awards.

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| kudo-award-cooldown | Determines in what time interval a player may award a kudo in seconds. <br>**Possible values:** Any integer<br>**Default value:** `900` | 

## kudo-award.notification
Notifies players about a kudo award. 

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| enabled | Enable/Disable Kudo-Award-Notification. <br>**Possible values:** `true` `false` <br>**Default value:** `true` | 
| notification-mode | Determines the notification mode. <br>**Possible values:** `broadcast` `private` <br>**Default value:** `broadcast` <br>`broadcast`: Sends a broadcast notification to all players <br>`private`: Sends a notification to the targetplayer and to the player who is awarding a kudo  | 
| enable-playsound | Enable/Disable playsound on a kudo award. <br>**Possible values:** `true` `false` <br>**Default value:** `true` | 
| playsound-type | Determines the playsound-type. <br>**Possible values:** all available values are listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) <br>**Default value:** `ENTITY_PLAYER_LEVELUP` | 

### Impressions
![notification-mode broadcast](https://media.giphy.com/media/zg1JlSMlPyK0iuLH9i/giphy.gif)
<br>Notification-Mode: `broadcast`
<br>
<br>
![notification-mode private](https://media.giphy.com/media/ShWHNC4YgZQjnBBxY8/giphy.gif)
<br>Notification-Mode: `private`
<br>

## kudo-award.limitation
Determines how many Kudos a player may receive in a time period.

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| enabled | Enable/Disable Kudo-Award-Limitation. <br>**Possible values:** `true` `false` <br>**Default value:** `true` | 
| cooldown | Determines the time period in seconds. <br>**Possible values:** Any integer <br>**Default value:** `86400` | 
| max-kudos-to-receive | Determines how much Kudos a player can receive. <br>**Possible values:** Any integer <br>**Default value:** `5` | 

### Impressions
Impression will be added.
<br>

## kudo-award.rewards.award-item
A player receives an item award as soon as the player gets a kudo.

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| enabled | Enable/Disable Award-Item. <br>**Possible values:** `true` `false` <br>**Default value:** `true` | 
| use-lore | Enable/Disable item lore. <br>**Possible values:** `true` `false` <br>**Default value:** `false` | 
| item | Determines the item. <br>**Possible values:** All available items are listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) <br>**Default value:** `COOKIE` | 
| item-name | Sets the item name. <br>**Possible values:** Any string, supports format codes <br>**Default value:** `&6Hot Baked Cookie` | 
| item-lore | Sets the item lore. <br>**Possible values:** Any string, supports format codes <br>**Default value:**<br>`- '&7Ingredients:'`<br>`- '&7- Wheat'`<br>`- '&7- Cocoa Beans'` | 
| amount | Determines the amount. <br>**Possible values:** Any integer<br>**Default value:** `1` | 

### Impressions
![award-item preview](https://i.ibb.co/Bsx0xjS/Award-Item.png)

## kudo-award.rewards.xp
Awards xp to player on kudo award.

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| xp | Number of xp to be awarded. <br>**Possible values:** Any integer <br>**Default value:** `0` | 

## kudo-award.rewards.command-rewards
Performs custom commands after a kudo.

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| enabled | Enable/Disable command rewards. <br>**Possible values:** `true` `false` <br>**Default value:** `false` | 
| commands| List of commands that are executed after an award. <br>**Possible values:** `Any command without '/'` <br>**Default value:** `- effect give %kudos_player_name% minecraft:speed 600` | 

## kudo-award.milestones
A milestone is sent after a certain, adjustable span of kudos.

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| enabled | Enable/Disable milestones. <br>**Possible values:** `true` `false` <br>**Default value:** `true` | 
| span-between-kudos | Determines the span in which a milestone is reached. <br>**Possible values:** any selectable number <br>**Default value:** `10` |
| enable-playsound | Enable/Disable playsound on a milestone. <br>**Possible values:** `true` `false` <br>**Default value:** `true` | 
| playsound-type | Determines the playsound-type. <br>**Possible values:** all available values are listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) <br>**Default value:** `ENTITY_PLAYER_LEVELUP` | 
 
### Impressions
![milestone preview](https://media.giphy.com/media/BXOwZprvPmBdhvmuif/giphy.gif)

## kudo-award.milestones.award-item
Grants an award item on a milestone.

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| enabled | Enable/Disable award-item on milestone. <br>**Possible values:** `true` `false` <br>**Default value:** `true` |
| use-lore | Sets an item lore. <br>**Possible values:** `true` `false` <br>**Default value:** `false` |
| item | Determines the item. <br>**Possible values:** All available items are listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) <br>**Default value:** `MILK_BUCKET` |
| item-name | Sets the item name. <br>**Possible values:** Any string, supports format codes <br>**Default value:** `&6Cold milk` | 
| item-lore | Sets the item lore. <br>**Possible values:** Any string, supports format codes <br>**Default value:**<br>`- '&7Suitable for cookies'` | 
| amount | Determines the amount. <br>**Possible values:** Any integer<br>**Default value:** `1` | 

## kudo-award.milestones.xp
Awards xp to player on milestone.

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| xp | Number of xp to be awarded. <br>**Possible values:** Any integer <br>**Default value:** `50` | 

## kudo-award.milestones.command-rewards
Performs custom commands on milestones.

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| enabled | Enable/Disable command-rewards on milestone. <br>**Possible values:** `true` `false` <br>**Default value:** `false` |
| commands| List of commands that are executed on a milestone. <br>**Possible values:** `Any command without '/'` <br>**Default value:** `- effect give %kudos_player_name% minecraft:health_boost 600` | 
