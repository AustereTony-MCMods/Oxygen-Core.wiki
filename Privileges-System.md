The privileges system allows you to configure some parameters for individual groups of players. The group has a name and a set of privileges with the given parameters. The privilege system can be disabled through the configuration file "oxygen_server.json" by setting the flag "enable_privileges" to "false".

For a group, you can configure the chat display options: prefix, postfix, prefix color, postfix color, nickname and chat color. To access these settings, you need to enable chat formatting in the "pivileges_server.json" file by setting the "enable_formatted_chat" flag to "true", you can also disable unnecessary options there.

Initially, there are two groups: "defaultGroup" and "operatorsGroup". All players use the defaultGroup rights by default. The "operatorsGroup" group contains a full set of privileges with the most convenient parameters and is intended for debugging and use by server operators. Removing these groups is prohibited.

Privileges duplicate configuration. For almost all settings in the configuration files there is a corresponding privilege. If you need to specify the value of a privilege, you must use the same value as in the config (seconds, minutes, etc.), as well as the same type of value.

When player connected to a server, all the settings of player group are synchronized with the client for the full functioning of the interfaces. You can disable synchronization by setting the "sync_privileges" flag to "false" in the "oxygen_server.json" file (not recommended).

Privilege system data is stored in two json files along the path ".minecraft\oxygen\worlds\<world-id>\server\privilege\". The file "groups.json" contains the settings of the groups, and "players.json" is a list of players indicating the group.

Setting up groups and access rights is done through a game chat or server console. To synchronize changes with the client, the player needs to reconnect to the server.

Command syntax: "/'command' 'argument' 'parameters...'". There may be several parameters, their order is not important. A parameter is preceded by a hyphen ("-") if a value is specified after it. A parameter without values ​​has a double hyphen ("-").

### Chat Commands

**Information**

"/privilege info <params...>"

Group list:

"/privilege info --groups-list"

Example: "/privilege info --groups-list"

Group information: 

"/privilege info --group-info -group <name>"

Example: "/privilege info --group-info -group operatorsGroup"

Group privileges list:

"/privilege info --group-privileges -group <name>" 

Example: "/privilege info --group-privileges -group operatorsGroup"

Check player group:

"/privilege info --player-group -player <username>" 

Example: "/privilege info --player-group -player AustereTony"

**Work with Groups**

"/privilege group <params...>"

Create group:

- Basic version:

"/privilege group --create -group <name>"

Example: "/privilege group --create -group vipGroup"

- Full version:

"/privilege group --create -group <name< -prefix <prefix< -suffix <suffix< -username-color <color< -prefix-color <color< -suffix-color <color< -chat-color <color<"

You can use only the necessary parameters.

Example: "/privilege group --create -group vipGroup -prefix VIP -prefix-color aqua"

Edit group:

WIP.

Remove group:

"/privilege group --remove -group <name>"

Example: "/privilege group --remove -group vipGroup"

**Work with Privileges**

"/privilege privilege <params...>"

To avoid frequent saving of data to disk when working with privileges, the indication to save data must be set manually. To do this, add the "--save" parameter when entering the command. If you do not save the changes, they will be reset after the restart. Only relevant for this command.

Add privilege to the group:

"/privilege privilege --add -group <name< -privilege <name< -value <value< (--save)" 

The "value" parameter defines the value of the privilege. The format of the value may differ depending on the type of privilege. 

To change value just add privilege with new value.

Example: "/privilege privilege --add -group vipGroup -privilege core:exposePlayersOffline -value true"

Remove privilege from group:

"/privilege privilege --remove -group <name< -privilege <name< (--save)" 

Example: "/privilege privilege --remove -group vipGroup -privilege core:exposePlayersOffline"

**Player Promotion**

"/privilege promote <param>"

Set player group:

"/privilege promote -group <name< -player <username<"

Example: "/privilege promote -group vipGroup -player AustereTony"

To reset a group, you need to add the player to the default group "defaultGroup".