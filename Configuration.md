# Configuration

Oxygen uses its own configuration system based on json files. Configuration files by default created in the "./minecraft/config/oxygen" folder when the game is launched for the first time. In addition to the configuration files, this folder also stores additional project data (privilege system data, presets, client settings, etc.), therefore it is not recommended to delete the entire oxygen folder - to reset the configuration, delete only
configuration files.

The parameters in the configuration files are in two sections: "client" and "server". Options in the section
"client" applies only to the client. The options in the server section apply to both the client and the server.
Also, some parameters from this section are synchronized with the client (when connected to the server) for the correct operation of graphical interfaces, etc.

## Core

Core has two configuration files: "core.json" and "core-privileges.json". The basic Oxygen settings and Core options 
are contained in the file "core.json", the file "core-privileges.json" contains the privilege system settings.

**Oxygen Configuration**

File structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Core/blob/info/wiki/images/oxygen_config.png)

Parameters:

 Client
 - "region_id" - [string] - identifier of the time zone in which the client is located (eg: "Europe/Moscow" or "UTC+3")
 - "data_save_peroid_seconds" [int] - data save period in seconds

   The data of all modules is saved only if there are changes, the period of checking for changes and saving set by this value (client data).
 - "enable_notifications_key" [boolean] - enable the "open notification menu" key

   If "true", then the key binding "open notification menu" will be created and added to the control settings menu.
 - "enable_accept_key" [boolean] - enable the "accept request" key

 - "enable_reject_key" [boolean] - enable the "reject request" key

 - "enable_interaction_key" [boolean] - enable the "interaction" key
 - "date_time_formatter_pattern" [string] - date display format pattern (for menus)

   Scheme for displaying the date in some menus specified by a string for the java DateTimeFormatter object.
 
 Server
 - "region_id" - [string] - identifier of the time zone in which the server is located (eg: "Europe/Moscow" or "UTC+3")

The time zone identifier is used to correctly determine the time zone in which the server is located and further work with time stamps. If you want the server to use a specific time zone, then you must specify it (https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). If you do not specify a time zone, then the default time zone defined by the system will be used.

 - "io_threads_amount" [int] - the number of threads for processing I/O operations

   Oxygen input and output operations are asynchronous, this parameter is responsible for the number of threads for processing these operations.
 - "routine_threads_amount" [int] - the number of threads for processing routine operations

   Most of the routine operations in Oxygen are asynchronous, this parameter is responsible for the number of threads to process these operations.
 - "scheduler_threads_amount" [int] - the number of threads for processing pending tasks

   Oxygen scheduled tasks are asynchronous, this parameter is responsible for the number of threads for processing these operations.
 - "data_save_period_seconds" [int] - data save period in seconds

   The data of all modules is saved only if there are changes, the period of checking for changes and saving
   set by this value (server data).
 - "sync_configs" [boolean] - allow synchronization of marked config options with clients

   Some configuration options of the "server" section are marked for synchronization with the client, this is necessary for the correct operation of graphical interfaces. If "true", then the configuration will be synchronized with the client when connecting to the server.
 - "enable_privileges" [boolean] (synchronized) - allow the use of the privilege system

   If true, then the built-in permission system will be used.
 - "sync_entities_health" [boolean] - enable synchronization of health of tracked entities

   Oxygen contains its own parameter tracker for tracked entities. If true, the health metrics of the monitored entities will be synchronized with the client.
 - "sync_entities_absorption_value" [boolean] - allow synchronization of the absorption value of tracked entities
 - "sync_entities_armor_value" [boolean] - enable synchronization of armor of tracked entities
 - "sync_entities_active_effects" [boolean] - allow synchronization of active effects of tracked entities
 
**Privilege Configuration**

File structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Core/blob/info/wiki/images/privileges_config.png)

Parameters:

 Server
 - "enable_formatted_chat" [boolean] (synchronized) - enable chat formatting (roles)

   If true, messages will be formatted according to the formatting set for the player role.
 - "enable_chat_formatting_role_management" [boolean] (synchronized) - allow changing the active chat formatting mode for the player

   If "true", then the player, if there are several roles, can switch the chat formatting from the list of available roles or disable it altogether.
 - "enable_custom_formatted_chat" [boolean] - enable the use of a custom pattern to format chat

   If true, then the formatting scheme represented by the "custom_formatted_chat_pattern" and "custom_formatted_chat_prefix_pattern" parameters will be used. The color of messages of players without roles (without formatting) and the color of additional characters in the formatting scheme is determined by the parameter "custom_formatted_default_chat_color".
 - "custom_formatted_chat_pattern" [string] - pattern for formatting the chat (if the player does not have a prefix)

   The formatting scheme of a player’s message in the absence of a prefix. The @username element is replaced with the username when sending the message.
 - "custom_formatted_chat_prefix_pattern" [string] - a pattern for formatting the chat (if the player has a prefix)

   The formatting scheme for a player’s message if there is a prefix The elements "@prefix" and "@username" are replaced with the prefix and username, respectively, when sending a message.
 - "custom_formatted_default_chat_color" [int] - default chat color index (index of TextFormatting element)

   The index of the TextFormatting enumeration element that defines the color of the chat and additional characters in the chat formatting schemes.
 - "show_prefix" [boolean] - show the prefix specified by the role
 - "enable_nickname_color" [boolean] - use the nickname color specified by the role
 - "enable_prefix_color" [boolean] - use the prefix color specified by the role
 - "enable_chat_color" [boolean] - use the message color specified by the role