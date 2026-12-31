# Minecwaft pack

The client pack for the Minecwaft server, in [packwiz](https://packwiz.infra.link/) format, in `full/`.

Players import a Prism Launcher instance from the server's owner once. Before each launch it runs
[packwiz-installer](https://github.com/packwiz/packwiz-installer) (MIT), which brings the instance up to date with
the pack. Settings follow the server owner's, apart from personal ones, such as controls, volume and video settings:
those are installed once as starting values and are then the player's own. Each player picks one of three profiles,
Full, Mid or Lite, for how much of their computer the game takes.

## Where the files come from

Files listed as `.pw.toml` link to Modrinth, and each player downloads them from Modrinth under their own
licenses. The rest are hosted here:

- The server's own mods.
- Builds of mods that have no NeoForge release for Minecraft 26.4 yet, each changed only to build for it, with
  their source:
  - Iris (LGPL-3.0): https://github.com/zrromano/Iris/tree/26.4-local
  - Selective Bounds (GPL-3.0): https://github.com/zrromano/SelectiveBounds/tree/26.4
  - Reach Behind (MPL-2.0): https://github.com/zrromano/reach-behind/tree/26.4
  - TodoList (MIT, `licenses/TodoList-LICENSE.txt`): https://github.com/spacehouse/todoList
- A build of Feeding Trough by sltworld (AGPL-3.0) in which the trough is a block of its own, with its source:
  https://github.com/zrromano/feeding-trough
- Resource packs: Glass Borders Connected and its fix, made for this server, and Stripped Signs by
  Duisterethomas (MIT, `licenses/Stripped-Signs-LICENSE.txt`), changed only to accept Minecraft 26.4's
  resource pack format.
