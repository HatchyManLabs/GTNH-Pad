# GTNH Pad

<img align="right" src=".github/hatchyman-labs.png" width="120" alt="HatchyManLabs">

GTNH Pad adds controller support to **GTNH 2.8.2 for Java 17–25**. You can mine, move stacks, look up recipes, and open your quest book. The mod is in development and runs on the client only.

> **NOT AN OFFICIAL MINECRAFT MOD. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**
>
> HatchyManLabs develops GTNH Pad independently of the GT New Horizons team and Sony. Contact HatchyManLabs at [hatchymanlabs@gmail.com](mailto:hatchymanlabs@gmail.com).

**PS5 controllers only for now.** On Linux x86-64 with SDL2, you can use a Sony DualSense or DualSense Edge over USB. Bluetooth input is confirmed on the DualSense Edge.

**Tap a D-pad direction** to run a quick action, or **hold it** to open its wheel. All four quick actions are **unassigned by default**. Set them in **Options → GTNH Pad → Taps**.

The **DualSense Edge back paddles** are also **unassigned by default**. Open **Options → GTNH Pad → Paddles** to set either one.

<p align="center">
  <img src="site/tool-mode.png" width="52%" alt="GTNH Pad in Minecraft with Tool mode selected on the D-pad Down wheel">
  <img src="site/dualsense.png" width="44%" alt="White PS5 DualSense controller">
</p>

To change modes on a compatible GregTech tool, hold **D-pad Down**, tilt the right stick toward **Tool mode**, then release the D-pad. You can customize the wheel layout in settings.

[Installation](#installation) · [Controls](#try-the-controls) · [Action wheels](#use-the-wheels) · [Settings](#adjust-the-controller) · [Future features](#future-features)

For an interactive control guide, open [`site/index.html`](site/index.html) in a browser from your local copy. It works offline.

<a name="install-a-local-build"></a>
<a name="build-and-install-locally"></a>

## Installation

Use the **GTNH 2.8.2 for Java 17–25** pack with Minecraft 1.7.10 and Forge 10.13.4.1614.

1. Once you have the GTNH Pad JAR, close the game and copy the JAR into your instance's `.minecraft/mods` folder.
2. Connect your controller over USB or pair your DualSense Edge over Bluetooth.
3. Launch GTNH, open **Options → GTNH Pad** and check for **Controller connected**. Move a stick to see its input bar respond.

## Try the controls

Enter a Survival world and stand on foot with both sticks centered.

| Input | In the world | Inventory and interaction screens |
| --- | --- | --- |
| Left stick | Tilt to walk or strafe | Move the cursor |
| Right stick | Look around | Move the cursor |
| Cross (×) | Jump | Left-click a slot, machine button or NEI control |
| L3 | Pick Block | Inactive |
| R3 | Toggle sneak on foot | Inactive |
| Circle | Hold to sneak on foot, press to dismount while riding | Back out one step with an empty cursor |
| Triangle | Open inventory | Inactive |
| Square | Swap hands through Backhand | Tap to find stored items, hold to find a placed block |
| Options (right of touchpad) | Open the pause menu | Escape, including resuming from pause |
| Create (left of touchpad) | Open Better Questing | Inactive |
| D-pad Up / Down / Left | Tap for an assigned quick action or hold for an eight-slot wheel | Inactive |
| D-pad Right | Tap for an assigned quick action or hold for the backpack wheel | Inactive |
| Edge back paddles | Run the assigned action once per press on foot | Inactive |
| R2 | Squeeze once to attack, hold to mine | Right-click |
| L2 | Use an item, interact, or place a block | Hold Shift |
| L1 / R1 | Previous / next hotbar slot, one step per press | Scroll up / down one step |

Double-tap forward to sprint under the pack's normal food and movement rules. Ease off the stick to stop. R3 stays on until you press it again, open a screen, mount, lose focus or disconnect. Center the sticks and release held buttons after closing a menu, switching windows or reconnecting. The touchpad keeps its existing mouse behavior.

In Survival, aim at a block you already have in the hotbar and tap L3 to select it. Tap Square once to swap the main hand with the offhand and again to swap back. Release the triggers before either action. While riding, use the right stick to look around and Circle to dismount. Vehicle steering stays on the keyboard.

Open a chest, crafting table, backpack or machine. Use either stick to move the same pointer as the touchpad. Tilt gently for small adjustments or fully to cross the screen. If a stick was already tilted when the screen opened, center it once. Click and drag with the touchpad or mouse as before.

Press Circle to close the screen. If you're carrying a stack, Circle keeps the inventory open and reminds you to place it. Options still sends Escape, which can drop items if your inventory is full. A focused search box, an NEI recipe or a machine's subpanel can take the first press. Press Circle again to back out another step.

By default, squeeze a trigger halfway to activate it. Release to a quarter of its travel to reset. L2 follows the pack's normal held-use behavior, so a long press can place several blocks. To check both bumpers, select slot 1 and press L1 to wrap to slot 9, then R1 to return. Holding a bumper should select just one slot.

## Use the wheels

Stand on foot with the HUD visible and finish using any item. A quick tap runs the assigned action once when you release the D-pad. An unassigned tap does nothing.

Hold a direction for **250 ms** to open its wheel. Tilt the right stick toward a label, then **release the D-pad while the stick is still tilted**. Center the stick afterward to resume looking. Center it before releasing or press Circle to cancel. Opening or canceling the wheel never triggers the quick action. The game keeps running while the wheel is visible.

**D-pad Left** groups navigation and prospecting. For example, assign **Map** to a Left tap to open JourneyMap directly. Holding Left still opens the wheel for waypoints, zoom and overlays.

**D-pad Right** gives you two choices. Tilt left for your worn standard backpack. If there's none, the equipment slot opens. The pack can take about three seconds to register a newly equipped bag. Tilt right for a held or worn Adventure Backpack. Stop sneaking to open a worn Adventure Backpack.

| Right stick | ↑ Up · Utilities | ↓ Down · Tools and gear | ← Left · Exploration |
| --- | --- | --- | --- |
| Up | Change camera view | GT tool mode | JourneyMap |
| Up right | WAILA settings | Mob info | Add waypoint |
| Right | Toggle WAILA | Targeted block uses | Zoom in |
| Down right | Toggle WAILA liquids | Baubles | Ore veins |
| Down | GTNH Pad settings | Nutrition | Waypoints |
| Down left | Map preset | Backpack equipment slot | Fluid map |
| Left | Map type | Targeted block recipe | Zoom out |
| Up left | Toggle info HUD | Calculator | Toggle minimap |

Tool mode needs a compatible tool, such as a GregTech bronze wrench. Block recipe and uses need a block under the crosshair with a matching NEI entry. WAILA's first lookup can take a moment. The OpenMods calculator opens chat ready for you to type an expression. Create still opens quests, Square swaps hands and L3 picks a block.

## Adjust the controller

Open **Options → GTNH Pad** or **Mods → GTNH Pad → Config**. From a world, hold D-pad Up, tilt the right stick down and release Up. Either stick moves the pointer on this page and Cross clicks. Use the touchpad to drag sliders or tap the minus and plus buttons for 1% steps.

- **Inputs** has independent movement, look and cursor deadzones. Trigger press and release thresholds apply to both triggers in gameplay and inventory. The bars show live input. Keep release below press so slight trigger motion won't repeat an action.
- **Taps** lets you assign a quick action to Up, Down, Left or Right. Select a direction, pick a built-in action or **Choose from Controls...**, then press **Done**. Select **Empty** to clear one direction or **Reset taps** to clear all four. The wheels keep their assignments.
- **D-pad Up**, **D-pad Down** and **D-pad Left** each have eight slots. Select a direction, then choose one of 23 built-in actions or Empty. The second page includes the backpack equipment slot, offhand swap, Pick Block and settings.
- **Paddles** lets you assign the left and right Edge back buttons independently. Select one, choose a built-in action or **Choose from Controls...**, then press **Done**. Select **Empty** to clear one paddle or **Reset paddles** to clear both. If your Edge profile already maps a paddle to another button, leave that paddle empty here to avoid duplicate actions.
- **Choose from Controls...** lists the game's bindings, including unbound actions. Browse by category with L1 and R1 to page through the list, or type an action, category or key to search. Press Cross or click a result.
- **Done** applies all tabs and saves to `config/gtnhpad.properties` in the current instance. **Cancel** discards edits. Existing assignments are preserved on upgrade. Choose **Reset wheel** on a tab to load its presets, then **Done** to keep them.

You can switch between the controller and keyboard or mouse at any time. Quick actions, wheels and paddles leave your key bindings alone and follow an action if you change its key later. Each shortcut sends one tap during gameplay. Normal modifiers such as Ctrl still apply. Some actions need a certain item, a particular screen, a sustained hold or a physical key. Try a built-in shortcut when available.

## Try the inventory controls

With nothing on the cursor, point at an item in NEI and tap Cross to see its recipes. Press Cross again on a recipe navigation button to change pages. Machine buttons also take one click per press. Holding Cross won't keep toggling them.

Open a recipe from a compatible crafting grid with the ingredients available. In this pack's NEI configuration, tap Cross on the **+** for a preview or hold L2 and tap Cross on **+** to fill the grid.

For a precise count, leave the cursor empty and point at a stack in a chest. Tap **R1** once per item you want to send to your inventory. **L1** pulls a matching item back into the hovered stack if there's room. Point at a stack on your side to reverse the direction. The bumpers send one mouse wheel step per press. Point at a panel to scroll it. NEI can move a whole recipe output at once, and custom machine slots can have their own wheel behavior.

Open a chest and release L2. With an empty cursor, hold L2 and tap Cross over a stack. It should move to your inventory. Keep holding L2 and tap Cross over another stack to move it too. Hover over a stack on your side to send it back. L2 alone lets you read Shift tooltips. It also works with touchpad clicks and R2.

Release L2. Right-click a stack of nine with R2 to pick up five. Tap R2 over an empty slot to put one there. Cross places the remaining four. Each press gives one click. The container decides which transfers it supports, including crafting outputs and machine slots. The controller skips clicks in Creative inventory and won't drop a carried stack outside slots. Use the touchpad for dragging.

## Find-It and quests

Hover over an item in an inventory or NEI with nothing on the cursor. Tap Square for the pack's **T** search through nearby inventories. Hold Square for **0.4 seconds** for the **Y** search for matching placed machines and supported blocks. The hold fires once. Blocks need a matching type and metadata, so a replacement block may require its modded item. Find-It can close the screen and turn you toward a match. Set down any carried stack first.

Create opens the pack's normal Better Questing page or bookmark while playing. In Better Questing, Nutrition and the fullscreen JourneyMap, either stick moves the pointer, Cross clicks, R2 right-clicks, and L1 / R1 scroll. On the map these wheel steps zoom in and out. Use Circle to back out. Options acts as Escape and the central PS button keeps its existing behavior.

If Triangle or the triggers do nothing, check the log for `gtnhpad` and make sure Inventory, Attack and Use Item each have their own binding in Controls. Hodgepodge can trigger multiple actions on a shared key.

## Future features

- **Still to test** — Reconnecting the Edge over Bluetooth during play and using Bluetooth with the standard DualSense.
- **Proposed** — Xbox and Nintendo Switch Pro controller support are under consideration.
- **For later** — Dedicated Matter Manipulator controls for players past HV.

---

GTNH Pad code © 2026 HatchyManLabs · [BSD 3-Clause License](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.md)

[DualSense photo by Alex Cochrane](https://commons.wikimedia.org/wiki/File:Playstation_DualSense_Controller.png) via Wikimedia Commons, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Shown at 960 × 849 pixels.
