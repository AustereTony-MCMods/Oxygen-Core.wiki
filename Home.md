# Oxygen

_Actual for Oxygen 0.11_

***RU version: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Home-RU)***

Oxygen is a set of modifications for the client and server that adds many extensions to the multiplayer game, as well as tools for creating an economy and various activities, inspired by the functionality of MMORPG games. A key feature is the use of graphical interfaces for all functions. The project contains an embedded system privileges for setting permissions for players.

The project consists of separate modifications (modules) using a common API. 

Currently available modules:

- [Daily Rewards](https://github.com/AustereTony-MCMods/Oxygen-Daily-Rewards/wiki)

- Exchange

- Friends List

- Groups

- Interaction (WIP)

- [Mail](https://github.com/AustereTony-MCMods/Oxygen-Mail/wiki/Home)

- Menu

- [Merchants](https://github.com/AustereTony-MCMods/Oxygen-Merchants/wiki/Home)

- Player Interaction

- Players List

- [Shop](https://github.com/AustereTony-MCMods/Oxygen-Shop/wiki/Home)

- [Store](https://github.com/AustereTony-MCMods/Oxygen-Store/wiki/Home)

- [Teleportation](https://github.com/AustereTony-MCMods/Oxygen-Teleportation/wiki/Home)

- [Trade](https://github.com/AustereTony-MCMods/Oxygen-Trade/wiki/Home)

**Addons**

- Currency Providers

[Oxygen Core](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Core) contains the project API and is required for all modules.

All Oxygen data is stored in a separate directory and cannot damage the data of players or the server.

### Configuration

**Information:** [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Configuration)

### Economy

To implement the economy, the project contains its own virtual currency system, which allows using several virtual currencies at the same time. By default, Oxygen adds three virtual currencies: coins [index 0], shards [1] and vouchers [2]. The currency coins is the base currency and is used in all modules. Additional currency may be used only in special modules.

It is possible to connect a new currency or replace an existing one from other modification with Currency Provider. 

Currently available currency support:

- Grand Econony (EnderPay, Forge Essentials, Sponge, Vault)

- FSMM

- FTB Money

- Legend of Zelda Mod

Graphical interfaces contain widgets for currencies: an icon, a tooltip with a name. These properties can be changed through configuration files.

**Information:** [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Economy)

### Privileges

The privilege system allows players to assign roles with a specific set of privileges and chat formatting. Roles have
the priority that is used to resolve privilege conflicts as well as chat formatting. Every player can have up to 5 roles. Roles are displayed when you hover over the player’s nickname in any menu.

The function of switching the active chat formatting is available if the player has several roles. It can be activated in configs.

Viewing information on your privileges and managing them (for operators) is available through a special menu.

Parameters can also be configured globally via configuration files or default privileges.

**Information:** [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Privilege-System)

### Presets

Presets are a system of additional settings with automatic synchronization when a client connects.

Existing Presets:

- [Item Categories](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Item-Categories)

## Navigation

**[Item Balcklists](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Item-Blacklists)**