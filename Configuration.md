To configure the basic parameters of Oxygen Core, several configuration files are used. All files located in the ".minecraft/config/oxygen/" folder. They will be created after the first launch of the game.

### Client Config

The "oxygen_client.json" file contains the client settings. The parameters of this config are not synchronized with the client when connected to the server.

_The type of value specified in brackets_

**Parameters**

"io_threads_amount" (int) -

The number of threads processing disk operations (reading and writing files).

"network_threads_amount" (int) -

The number of threads processing network operations (sending and reading packets).

"routine_threads_amount" (int) -

The number of threads processing the remaining operations.

"scheduler_threads_amount" (int) -

The number of threads processing the operation scheduler.

"interact_with_rmb" (boolean) -

Defines how to interact with entities and objects. When set to "true", the right mouse button will be used for interaction (instead of creating an key binding).

### Server Config

The file "oxygen_server.json" contains the server settings. The parameters of this config are not synchronized with the client when connected to the server.

_The type of value specified in brackets_

**Parameters**

"io_threads_amount" (int) -

The number of threads processing disk operations (reading and writing files).

"network_threads_amount" (int) -

The number of threads processing network operations (sending and reading packets).

"routine_threads_amount" (int) -

The number of threads processing the remaining operations.

"scheduler_threads_amount" (int) -

The number of threads processing the operation scheduler.

"shared_data_save_delay_minutes" (int) -

Data recording interval (total player data) in minutes. Data is recorded only when there is a change.

"players_data_save_delay_minutes" (int) -

Interval of data recording (personal data of players) in minutes. Data is recorded only when there is a change.

"sync_configs" (boolean) -

Determines whether some configs will be synchronized with the client when the player connects to the server.

"enable_privileges" (boolean) -

Determines if the privilege system is active.

"sync_privileges" (boolean) -

Determines whether the player’s privileges will be synchronized with the client when the player connects to the server.

### Privileges Config

The file "privileges_server.json" located in the subfolder "privilege/" contains the server settings of the privilege system. The parameters of this config are not synchronized with the client when connected to the server.

_The type of value specified in brackets_

Parameters:
"enable_formatted_chat" (boolean) -

Determines if chat formatting is active. The privilege system, in addition to setting rights, adds the setting of prefixes, suffixes and their colors in the chat.

The functions of the remaining parameters of this config should be obvious.

