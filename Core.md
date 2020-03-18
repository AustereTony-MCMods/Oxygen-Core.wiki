# Core

The module is the basis of the project and adds the player activity statuses, the economy, the notification system (requests) and a privilege system for working with permissions. In addition, there is a menu of client settings.

### Configuration

Information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Configuration)

### Economy

Information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Economy)

### Privilege System

Information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Privilege-System)

### Commands

Information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Commands)

### Activity Statuses

Activity statuses (online, away, not disturb, offline) are created for the convenience of interaction between players. Players offline but being on the server does not appear in the lists and will not receive requests. For offline players on hover the status icon displays the time of the last activity (for players in the list of friends, group members, etc.).

### Notifications

The notification menu is designed to store incoming requests and important messages. By default, opens by pressing the "N" key (the key can be disabled through the config) or with the command "/oxygenc core -notifications". All notifications are reset when you exit the game.

It is possible to send a system notification using a chat command available to operators and the console: "/oxygenop core -notification {target} {message}".

The target can be a player’s nickname or selector (only players, excluding @a) or pointer "-all" (send to all player online).

Usage example:
"/oxygenop core -notification -all The server will be restarted within 10 minutes."

**Requests**

Requests are used to confirm the actions of other players (friend request, voting, etc.). Latest active request will 
be displayed in the overlay (can be disabled through the settings menu), all the rest will be in the notification menu. By default, the "R" key is used to accept the request, to reject the "X" (the keys can be disabled through the config). The chat commands are: "/oxygenc core -request -accept" and "/oxygenc core -request -accept".

### Client Settings

The settings menu is used to configure the client and graphical interfaces. You can open the menu with the command "/oxygenc core -settings" or through the general menu (Oxygen Menu). Settings are stored in the "settings.json" file in the ".minecraft/config/oxygen/data/client/settings/" folder. In the case of manual editing, the settings can be reloaded with the command "/oxygenc core -settings -reload-settings".