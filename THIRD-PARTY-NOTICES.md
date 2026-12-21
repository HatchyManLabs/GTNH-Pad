# GTNH Pad third-party notices

**NOT AN OFFICIAL MINECRAFT MOD. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**

HatchyManLabs develops GTNH Pad independently of the GT New Horizons team and Sony. Contact HatchyManLabs at [hatchymanlabs@gmail.com](mailto:hatchymanlabs@gmail.com).

The [BSD 3-Clause License](LICENSE) covers HatchyManLabs' original GTNH Pad code, including the native controller bridge. Other projects and assets retain their own terms. The JAR contains these notices and the accompanying license texts under `META-INF/`.

## Game and mod loader

Players supply [Minecraft Java Edition](https://www.minecraft.net/en-us/eula) and [GT New Horizons 2.8.2](https://github.com/GTNewHorizons/GT-New-Horizons-Modpack/tree/2.8.2) separately. GTNH Pad includes no copy of the game, modpack or other mods.

| Component used at runtime | License and use |
| --- | --- |
| Minecraft Forge 10.13.4.1614 | [Minecraft Forge Public Licence 1.0](licenses/MinecraftForge.txt) covers Forge. GTNH Pad uses its client events and hooks. |
| [Forge Mod Loader 7.99.40.1614](https://github.com/MinecraftForge/FML/tree/1.7.10) | [GNU LGPL 2.1 or later](licenses/LGPL-2.1.txt) covers the loader and its use for mod registration, input events and configuration. |
| [RetroFuturaBootstrap 1.0.11](https://github.com/GTNewHorizons/RetroFuturaBootstrap/tree/1.0.11) and [lwjgl3ify 2.1.16](https://github.com/GTNewHorizons/lwjgl3ify/tree/2.1.16) | [GNU LGPL 3.0](licenses/LGPL-3.0.txt), incorporating [GNU GPL 3.0](licenses/GPL-3.0.txt), covers these libraries and their use. GTNH Pad uses the bootstrap plugin API to add controller Shift input to lwjgl3ify's keyboard checks in memory. |

The libraries load from the player's installation. Users may replace them with interface-compatible builds and debug modifications to them.

## Controller, graphics and logging

- The included Linux library `libgtnhpad.so` is built from GTNH Pad's own C source. It dynamically loads the system's [SDL2](https://www.libsdl.org/) (Sam Lantinga, [zlib license](licenses/SDL2.txt)) and the C library. The GNU C Library uses the [GNU LGPL 2.1 or later](licenses/LGPL-2.1.txt) for its main library.
- The game environment provides [LWJGL](https://github.com/LWJGL/lwjgl3/blob/3.3.3/LICENSE.md) for graphics and input, [ASM](https://asm.ow2.io/license.html) for bytecode handling and Apache Log4j for logging. LWJGL and ASM use BSD 3-Clause licenses. Log4j uses the [Apache License 2.0](licenses/Apache-2.0.txt).

## Mod integrations

Shortcuts call installed mods or use their registered key bindings. These include JourneyMap, NotEnoughItems, WAILA, FindIt, Better Questing, VisualProspecting, Nutrition, Backpacks, Adventure Backpack, Baubles Expanded, ModularUI 2, Backhand and GregTech. Their respective authors retain the rights to their code and assets.

JourneyMap 5.2.10 FairPlay credits Techbrew LLC (2011–2017) and lists [GNU LGPL 2.1](licenses/LGPL-2.1.txt) and separate modpack distribution terms in its `license.txt`. The [GTNH edition of NotEnoughItems](https://github.com/GTNewHorizons/NotEnoughItems) lists [GNU LGPL 3.0](licenses/LGPL-3.0.txt). WAILA 1.8.15 by ProfMobius uses [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Build tools and player guide

The Gradle wrapper in the source repository retains its [Apache License 2.0](licenses/Apache-2.0.txt) and original notices. The controller image in the player guide is the 960 × 849 preview of [Alex Cochrane's DualSense photograph](https://commons.wikimedia.org/wiki/File:Playstation_DualSense_Controller.png), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The wrapper and guide images stay outside the mod JAR.
