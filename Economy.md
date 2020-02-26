# Economy

To implement the economy, the project contains its own virtual currency system, which allows using several virtual currencies at the same time. There are three virtual currencies: coins [index 0], shards [1] and vouchers [2].
The currency "coins" is the base currency and is used in all modules. Additional currency can only be used in special modules (in Merchants for example). The maximum virtual currency value is java Long.MAX_VALUE (9,223,372,036,854,775,807).

The currency balance is stored individually for each player and is loaded only when the player is connected to the server (entering the world). If you want to add your own implementation for the currency, write your own Currency Provider.

Graphical interfaces contain widgets for currencies: an icon, a tooltip with a name. These properties can be changed through files. configuration of the corresponding currency, the files are located in the ".minecraft/config/oxygen/data/client/properties/currency/" folder. To reload properties there is a command: "/oxygenc core -settings -reload-properties".

## Chat Commands

To work with the players currency balance, there are commands available to operators and console. The target player must be online.

**Balance check:** "/oxygenop core -currency -balance {target} {currency index}"

Usage example: "/oxygenop core -currency -balance @s 0"

**Setting balance:** "/oxygenop core -currency -set {target} {currency index} {value}"

Usage example: "/oxygenop core -currency -set AustereTony 2 1000"

**Replenish balance:** "/oxygenop core -currency -add {target} {currency index} {value}"

Usage example: "/oxygenop core -currency -add AustereTony 1 100"

**Balance reduction:** "/oxygenop core -currency -remove {target} {currency index} {value}"

Usage example: "/oxygenop core -currency -remove @s 0 1000"

## Currency Providers

There is the possibility of connecting a new currency or replacing an existing one from other modifications using Currency Providers. By default, any provider will replace the "coins" [index 0]. In order to change this or add a new currency is required change the currency index in the provider’s config, the range of available indixes is from 0 to 127. To avoid conflicts with the new Oxygen currency, which will be added later it is recommended to specify an index greater than 10.