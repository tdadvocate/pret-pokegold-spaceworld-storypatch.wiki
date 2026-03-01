## Story Mode V17 (Upcoming)
* Fixed cut tree in Old City
* Added cut tree to eastern side of Silent to reduce risk of soft locks
* Fixed all water spawn locations to be functional
* Fixed Cave and Power Plant tilesets to have modern collision (need to figure out pitfalls/grass in Cave later)
* > _Also fixed half of the mart collision that was apparently missed_
* Power Plant added to Route 18 so it is fully explorable now
* > _It uses a different palette for the time being while I figure out how to fix the original one_
* Corrected fly point in Birdon to be the new PokeCenter postion
* Actually fixed the smaller mart maps for High Tech, Old, and North (hopefully)
* Added access to Ruins of Alph through Font including Unown spawns inside the ruins (use Lapras to surf up the waterfall)

## Story Mode V16
* Resolved bug preventing saving introduced in V15
* Removed extra debug warp points as this is what caused the save bug
* Tweaked lots of maps to be more in line with later designs of the maps (see these commits for more imfo --------------)
* > _This includes some new tiles being made to match the changes_
* > _Some weird issues in the newer maps were fixed based on what made the most logical fixes planned for by GF_
* > _Cut tree in northern Old City is able to be walked through until the cut bug for this location can be fixed_

## Story Mode V15
* Shiny Pinkmon sprite palettes have been corrected for SGB users ([eisnerguy1 code](https://github.com/pret/pokegold-spaceworld/commit/724922d535d179323c7d981a2ecaca8006c08173))
* Enabled the use of the Poison Stone and Heart Stone evolutions (tips from eisnerguy1)
* > _Most mon that use these stones can't be caught in the wild so not sure what to do about this yet_
* Old Town map file reversion to utilise below change
* Old Town, High Tech, and North PokeMarts sizes corrected ([eisnerguy1 code](https://github.com/pret/pokegold-spaceworld/commit/538bef1988b1a43f24857db20f52152b3b2714b8))
* Extended Debug Warp menu to include the hidden 29 maps
* > _Some maps are not explorable outside of the Field Mode as it requires the ability to walk through walls that is exclusive to that mode (may add to Story but unlikely)_
* Finally removed the Demo Lab Lockout (I think)
* Demo Blackout Reset is FINALLY gone!
* > _Party does not automatically heal so make sure not to get into another encounter before healing manually_
* > _If you lose against a trainer, that trainer is still marked as defeated and cannot be rematched for some reason_

## Story Mode V14-2 (HOTFIX)
* Fixes issue with patch not applying properly on baserom

## Story Mode V14
* Debug PC now acts as a full PC instead of just Pokémon storage
* > _This inadvertently allows you to use the PC in the Player's bedroom as a full PC as well after acquiring your starter_
* Nanami will now give several new items in place of the Pokéballs
* > _Masterballs, Rare Candies, & Placeholder TM at the very least (Can only give 8 items counting holders so not sure what to give)_
* Fixes all Ball items to actually be stored in the Ball Holder like TMs/HMs are in the TM Holder
* > _Also included TM Holder for testing_
* Adds Debug Cut to the Debug Menu
* > _This is at the bottom of the second page_

## Story Mode V13
* Fixed bug introduced in either V12 or V11 that caused Rival Battle to become bugged like it originally did
* Adjusted Old City's Mart to properly fit in the smaller size that it was adjusted to at some point in development that caused map corruption
* > _This is an approximation based on other Mart maps but in the smaller 6 tile width instead of the seemingly standard 8 tile width_

## Story Mode V12
* All used tilesets have been updated/corrected
* > _Will eventually go back for the unused tilesets like Cave, Power Plant, SS Anne, and SS Anne Dock once they are needed/accessible_
* > _The world is now technically 100% functional (including wild Pokémon but not including scripts after Route 1 Gate to Old City)_

## Story Mode V11
* Sadly brings back the locked door text for Oak's Lab as this was causing the game to crash for some reason.
* Added proper collision data for Old City, West (City), Baadon (City), all of their connecting routes (that share the same tilesets), and all route gates
* > _This opens up roughly 30-40% of the map as mostly functional (including wild Pokémon but not including scripts after Route 1 Gate to Old City)_

## Story Mode V10
* Implemented the Continue Game option on the title screen
* > _Selecting this option without having saved before will cause the game to crash_
* Removed locked door text for Oak's Lab so that the player may now enter freely
* Made the forced Rival end demo text at the end of Route 1 not trigger automatically
* > _Talking to the Rival will cause the dialogue to trigger as normal and send the player back to the title screen (need a better solution)_

## Story Mode V9
* Added partial support for the Debug Menu version of Bill's PC
* > _This will crash the game if accessed before getting your starter Pokémon_
* > _There is only one box with roughly 20 spaces but the release feature does function properly from my limited testing_
* Adjusted the amount of PokéBalls that Nanami gives you after you defeat your rival from 6 to 99
* > _Her dialogue still states that she is giving you 6 because this is only temporary while I work on better systems of implementation for getting items_

## Story Mode V8
* Changed start menu to show the save option
* > _Save does not actually work at this moment in time_
* Added in Field Debug Menu (Activated by holding B and Start at the same time)
* > _This allows users to heal their party as well as some other features_

## Story Mode V7
* Removed the demo barricades at the North and East exits of Silent Hill
* > _DO NOT GO TO THE EAST UNTIL YOU HAVE RECEIVED YOUR STARTER!!!! Doing so will cause a soft lock of the game._

## Story Mode V6
* Implemented Rival battle
* > _The Rival's name is currently messed up (Shows the text of "<rival's name>'s has started a battle!") but attempting to fix this later_

## Story Mode V5 (Beginning of rewrite)
* Enable Story Mode
* Change Title Menu Option from "Play Pokémon" to "New Game"
* Re-enabled all Pokémon evolutions