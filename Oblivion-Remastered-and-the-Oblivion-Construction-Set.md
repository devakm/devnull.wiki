Oblivion Construction Set (and CSE) does not fully support the Remastered version due to the added reguirements of the UE5 layer. Most of these issues can be solved using xEdit scripts, but the workflow to do this involves significant post-processing steps using xEdit scripts after making changes in CS. 

Requirements: CSE, xEdit 4.1.5o (only available on xEdit Discord channel), UE4SS, TesSyncMapInjector, Magic Loader 2.
- https://www.nexusmods.com/oblivion/mods/36370
- https://www.nexusmods.com/oblivionremastered/mods/32
- https://www.nexusmods.com/oblivionremastered/mods/282
- https://www.nexusmods.com/oblivionremastered/mods/1966
- https://www.nexusmods.com/oblivionremastered/mods/1272

Post-processing steps using xEdit scripts. 
- Run xEdit [Fix and Port Script](https://www.nexusmods.com/oblivionremastered/mods/1132) on all cell REFRs except those that point to a LVLC. 
- Run one of the xEdit **Magic** scripts to generate a [Magic Loader 2](https://www.nexusmods.com/oblivionremastered/mods/1966) localization JSON for all in-game text. These are [Magic Keystrings](https://www.nexusmods.com/oblivionremastered/mods/4731), Magic Messages, and Magic Cell Exporter by [Pandreya]( https://next.nexusmods.com/profile/Pandreya/mods?gameId=7587) 

- New objects must use [UE4SS](https://www.nexusmods.com/oblivionremastered/mods/32) and [TesSyncMapInjector](https://www.nexusmods.com/oblivionremastered/mods/1272 ) to map the Oblivion FormId to a UE5 form path. 
- Most Cell changes/additions require extra data to register with UE5 layer, which can be solved using the [xEdit fixmod script](https://www.nexusmods.com/oblivionremastered/mods/1132) 

Some issues have still not been solved, though. Here is a partial list:
- Most additions to vanilla cells work fine if you follow the above steps, with the notable exception of most new light sources.
- New light sources (i.e., new light source base objects) do not work and will crash the game. New cell placements of vanilla light sources do not crash the game, but also have no visible effect.
- Many vanilla cell changes will not be reflected in-game without also changing the map in UE5.
- New cells are supported by Magic Loader 2, but pathgrids, lighting, and water level have not been fully decoded yet.
- Fan developers are working on projects to close this gap by creating a plugin compiler to build UE5 maps. 
- The Construction Set (and CSE) Script Compiler works fine for Remastered except when you need to pass Script Variables to the new message Localization layer in UE5. 
- Plugins altered to run in Remastered cannot be reliably opened in Construction Set, but CSE seems to handle Remastered quirks much better (or at least ignore them).

Script Message Variables:
- There is a good description of this issue and how to hack it with a hex editor here: https://forums.nexusmods.com/topic/13515673-oblivion-remaster-cant-get-message-function-to-print-variable-with-g-or-0f/ 
- I created a python script to automate most of the above script variable patching process here: https://github.com/devakm/OblivionRemastered_SCDA_message_patcher
- I verified this solution works with ML2 localization files.
- An alternate way to tackle this problem is to use [Mad OBScript Extender](https://www.nexusmods.com/oblivionremastered/mods/4819) + [ConsoleUtils - UE4SS](https://www.nexusmods.com/oblivionremastered/mods/5021). However, this means also abandoning localization support for any scripts that need a variable passed in.
- Support for this quirk of Remastered would be better handled directly in CSE, but for now at least the patcher script implements Hexaee's suggested fix at scale, making it an easily repeatable workflow process step for multiple messages in multiple scripts for a specific plugin. 

All artwork, text and many settings are now in the UE5 layer, which can be modified only using UE tools such as FModel, retoc, and UAssetGUI, but these tools are out of scope for this page currently.
