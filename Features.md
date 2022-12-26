## Kudo-Award-Notification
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

## Milestones
A milestone is sent after a certain, adjustable span of kudos.
<br>Currently it's only a costum message with a costum playsound. 

### Configuration
| Option | Description | 
| ------------- | ------------- | 
| enabled | Enable/Disable milestones. <br>**Possible values:** `true` `false` <br>**Default value:** `true` | 
| span-between-kudos | Determines the span in which a milestone is reached. <br>**Possible values:** any selectable number <br>**Default value:** `10` |
| enable-playsound | Enable/Disable playsound on a milestone. <br>**Possible values:** `true` `false` <br>**Default value:** `true` | 
| playsound-type | Determines the playsound-type. <br>**Possible values:** all available values are listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) <br>**Default value:** `ENTITY_PLAYER_LEVELUP` | 

### Impressions
![milestone preview](https://media.giphy.com/media/BXOwZprvPmBdhvmuif/giphy.gif)

