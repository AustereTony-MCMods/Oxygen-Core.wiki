# Oxygen: Core Commands

Commands are registered as arguments to the Core commands: "/oxygenc", "/oxygens" and "/oxygenop".

### Client

**Open the privileges menu:** "/oxygenc core -privileges"

**Open the privileges management menu:** "/oxygenc core -privileges -management"

**Get the client player privilege value:** "/oxygenc core -privileges -get-value {privilege id}"

**Get the client player balance:** "/oxygenc core -currency -balance {currency index}"

**Open client settings menu:** "/oxygenc core -settings"

**Reload client settings:** "/oxygenc core -settings -reload-settings"

Settings are stored in the "settings.json" file in the ".minecraft/config/oxygen/data/client/settings/" folder.

**Accept latest pending request:** "/oxygenc core -request -accept"

**Reject latest pending request:** "/oxygenc core -request -reject"

**Get pointed entity id:** "/oxygenc core -entity -get-id"

**Get pointed entity UUID:** "/oxygenc core -entity -get-uuid"

**Get held item JSON serialized data:** "/oxygenc core -item -to-json {file name (single world, without '.json')}"

File will be created in the ".minecraft/config/oxygen/data/client/core/itemstack/" folder.

### Server - Operators

**Add privileged role to player:** "/oxygenop core -privileges -add-role {target} {role id}"

_Available for: console, player_

**Remove privileged role from player:** "/oxygenop core -privileges -add-role {target} {role id}"

_Available for: console, player_

**Get player currency balance:** "/oxygenop core -currency -balance {target} {currency index}"

_Available for: console, player_

**Add currency to player:** "/oxygenop core -currency -add {target} {currency index} {value}"

_Available for: console, player_

**Remove currency from player:** "/oxygenop core -currency -remove {target} {currency index} {value}"

_Available for: console, player_

**Set player currency:** "/oxygenop core -currency -set {target} {currency index} {value}"

_Available for: console, player_

**Send notification to all players online:** "/oxygenop core -notification -all {notification}"

**Send notification to player:** "/oxygenop core -notification {target} {notification}"

_Available for: console, player_

**Execute script from chat:** "/oxygenop core -script -chat {script}"

Requires script adapter.

_Available for: console, player_

**Execute script from file:** "/oxygenop core -script -file {full name with file extension (.ts, .groovy, etc.)}"

Script file must be stored in the ".minecraft/config/oxygen/data/server/core/scripts/" folder. Requires script adapter.

_Available for: console, player_