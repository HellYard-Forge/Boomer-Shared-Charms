# Install BOOMER Shared Player Charms

This mod shares player charms across a multiplayer game. Minecart upgrades and Boomer charms are not included.

## What every player needs

Every player, including the host, needs:

- BOOMER with BepInEx 5 installed
- The same version of the Shared Player Charms mod
- The BOOMER Modding Host plugin that comes with the mod

The host runs the server-side sharing and save synchronization. Other players still need the plugin files so their game can receive and apply the shared charms.

## Install

1. Close BOOMER.
2. Install BepInEx 5 for BOOMER if it is not already installed. Run the game once so BepInEx creates its folders, then close the game.
3. Open the game's BepInEx\plugins folder. For the default Steam install, it is:

   ```text
   C:\Program Files (x86)\Steam\steamapps\common\BOOMER\BepInEx\plugins
   ```

4. Extract the SharedPlayerCharms zip into BepInEx\plugins. Copy the two folders from the ZIP so the result is:

   ```text
   BepInEx\plugins\BoomerModding\BoomerModding.Host.dll
   BepInEx\plugins\BoomerModding\BoomerModding.Framework.dll
   BepInEx\plugins\SharedPlayerCharms\BoomerModding.SharedPlayerCharms.dll
   BepInEx\plugins\SharedPlayerCharms\BoomerModding.Framework.dll
   ```

   Keep the BoomerModding and SharedPlayerCharms folders. Do not place the DLLs directly in BepInEx\plugins.

5. Repeat these steps for every player who will join, including the host. Everyone should use the same mod version.
6. Start BOOMER and load or host the game as usual. The mod applies the host's saved player charms to connected players after a saved run loads. Players who join later receive the host's current charms when their player joins.

## Check that it loaded

Open BepInEx\LogOutput.log in the game's folder. Look for:

```text
Shared player charms enabled.
```

If the plugin does not load, check that both plugin folders above contain their DLLs and that all players have the required BepInEx 5 installation.
