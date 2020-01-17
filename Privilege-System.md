# Privilege System

The privilege system allows players to assign roles with a specific set of privileges and chat formatting. Roles have priority, which is used to resolve privilege conflicts, as well as chat formatting. Each player can have up to 5 roles. Roles displayed on hover the cursor on the player’s nickname in any menu. The maximum number of roles for a server is 127 (0.10).

Oxygen adds the role "Operator" [id/priority 100], which contains a set of privileges with recommended values ​​for the operator. This role cannot be deleted or edited.

Roles can have privileges, which are identified values ​​of a certain type. Values privileges can override configuration settings or add additional permissions to players. By default, players do not have roles, and operators have full access to privilege settings.

Any player can view a list of their roles, the current formatting of the chat (and change it) and a list of privileges for each role in the privilege menu. The privilege menu can be opened with the command "/oxygenc core -privileges". Privileges System management are made through the menu in the "Roles" sections (creating, editing roles and managing the list of privileges) and "Players" (adding and removing roles to players). The "Roles" and "Players" sections are available only to operators.

_Note: Changes in the "Players" section are not automatically synchronized with client in version 0.10. To see the changes, you need to re-open the menu._

### Creating Roles

Creating a role is done through the privileges menu in the "Roles" section (for operators only).

When creating a role, you must specify:
 - Name

   The role name will be displayed in the privilege menu and when you hover over the player’s nickname in any menu.
   May contain spaces, length must not exceed 24 characters.
 - Identifier/Priority

   The identifier must be a number from 0 to 127 and must bu unique. The identifier is also
   role priority. The higher the priority (the greater the number), the higher the importance of the role. If a player has roles with the same privileges,
   the privilege value from a higher priority role will be used (same to chat formatting).
 - Prefix (Optional)

   The prefix will be shown in the chat when sending a message. May contain spaces, length must not exceed 16 characters.
 - Role Name Color

   It will be used in the privilege menu and when you hover on the player’s nickname in any menu.
 - Prefix color

   Will be used when sending a chat message.
 - Nick's color

   Will be used when sending a chat message.
 - Chat Color

   The color of the chat message.
   
When adding a role privilege, you must enter the privilege value in accordance with the specified value type (boolean, int).

### Player Roles Management

You can add a role to a player or remove it in the privileges menu in the "Players" section. To do this, use the appropriate contextual options for the player (the context menu is called by clicking RMB on the player’s nickname). This section displays online players and players who already have roles. Changes in this section are synchronized only when the menu is reopened.

In addition, adding and removing roles is also available using commands. Commands are available to operators (permission level 2) and the console.

The user name or selector can be used as the target (only players, except @a).

**Adding a role to a player:** "/oxygenop core -privileges -add-role {target} {role id}"

Example: "/oxygenop core -privileges -add-role @s 100"

**Removing a player role:** "/oxygenop core -privileges -remove-role {target} {role id}"

Example: "/oxygenop core -privileges -remove-role AustereTony 100"

## Core

Privileges added by Core:

  - "core:exposeOfflinePlayers" [id - 10, type - BOOLEAN] - the ability to see players online with "offline" activity status and interact with them (in the menu).
  