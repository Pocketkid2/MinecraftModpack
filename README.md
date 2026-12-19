# Adam's Minecraft Modpack

Based on "The 1.12.2 Pack" (v1.6.6) from the Technic Launcher

### Changes
1. [ThermalDynamics](https://www.curseforge.com/minecraft/mc-mods/thermal-dynamics) has been updated to a custom fork maintained by me. The only change currently is that I added fun sounds to Viaducts.
2. [ThermalInnovation](https://www.curseforge.com/minecraft/mc-mods/thermal-innovation) has been updated to a custom fork maintained by me. The only change currently is that I allowed Hypoinfusers to store milk instead of a potion, which removes potion effects instead of adding them.
3. [OpenBlocks](https://www.curseforge.com/minecraft/mc-mods/openblocks) has been updated to a custom fork maintained by me. The only change at the moment is that I updated the grave feature to store full XP points in addition to inventory items.
4. [LoliASM](https://www.curseforge.com/minecraft/mc-mods/lolasm) has been updated to 5.31 from 5.28. The mod also goes by the name "CensoredASM" so you will need to remove the previous mod file with that name from the mods folder before booting up after installing the new one
5. [VoxelMap Fixes](https://www.curseforge.com/minecraft/mc-mods/voxelmap-fixes) has been updated to 1.1.3.1, a [custom fork](https://github.com/Pocketkid2/VoxelMapFixes/releases/tag/1.1.3.1) maintained by me. The only change currently is that modded grass, leaves, etc. in unloaded chunks keep their biome color on the map instead of looking washed out.

### Additions
1. [Building Gadgets](https://www.curseforge.com/minecraft/mc-mods/building-gadgets) - adds a replacing gadget and building gadget which are extremely useful for large creations
2. [Storage Drawers](https://www.curseforge.com/minecraft/mc-mods/storage-drawers) (+ Chameleon library) - adds super high density mass storage of individual items via "drawers"
3. [Light Level Overlay](https://www.curseforge.com/minecraft/mc-mods/light-level-overlay-reloaded) - Press F4 to see the light level (0-15) of all flat surfaces, to determine if mobs can spawn (the color indicates mob spawning ability, unless you already know that 7 or lower can spawn mobs)
4. [Optifine](https://optifine.net/home) - helps with framerate and adds some other fun things like zoom by pressing C
5. [MalisisDoors](https://www.curseforge.com/minecraft/mc-mods/malisisdoors) + [MalisisBlocks](https://www.curseforge.com/minecraft/mc-mods/malisisblocks) (+ MalisisCore library) - Fancier doors and things like player sensors
6. [Flan's mod](https://www.curseforge.com/minecraft/mc-mods/flans-mod-5-5-2) with all official content packs - Lots of guns and military vehicles, but in Minecraft! (custom fork maintained by me with a couple fixes patched in)

### Installation (assumes you already have The 1.12.2 Pack 1.6.6 installed)
1. Click on the green button on this site labeled "Code"
2. Click "Download ZIP"
3. Extract the downloaded zip file to a folder, and keep the file explorer open to where you see "Flan" and "mods" folder inside
4. In the Technic Launcher, under the Modpacks tab, select "The 1.12.2 Pack" (it is assumed that you have v1.6.6 installed at this point)
5. Click "Modpack Options" next to the gear button
6. On the right side of the "Install Folder", click the "Open" button. It will open the file explorer to a specific location, leave it open.
7. Copy the "Flan" and "mods" folder from earlier into this new install folder you see. NOTE: You must go into the mods folder and manually remove the older versions of ThermalDynamics, ThermalInnovation, OpenBlocks, and VoxelMapFixes to avoid mod conflicts. Also, you must remove CensoredASM which ships with the modpack, as it has been replaced by LoliASM (see [above](#changes)).
8. In the install folder, open `config\loliasm.cfg` in a text editor and change `B:releaseSpriteFramesCache=true` to `B:releaseSpriteFramesCache=false`. Without this, VoxelMap randomly draws some blocks as pure black on the map.
9. Once it is done, close all the file explorers and boot up the game by hitting Play in the Technic Launcher
10. Wait for the game to boot, and you should see a higher mod count (367 or so) at the main menu
11. Congrats, the modpack additions are now installed! Now set your controls and options and go have fun!
