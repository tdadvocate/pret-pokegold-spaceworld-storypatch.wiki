## New Bugs:
* Blackout doesn't heal party (heal before next encounter or you WILL crash)
* Blackout to trainer marks them as defeated instead of unbattled (no rematches)

## MAJOR:
* Selecting the Continue Game option on the title screen without having a save made will cause the game to crash
* Encountering a wild Pokémon to the East (and possibly North) of Silent Hills before receiving your starter will cause a soft lock that requires a restart to resolve.
* Opening the Debug Menu version of Bill's PC  or the one in the Player's bedroom before getting your starter Pokémon will cause the game to crash
* Talking to the rival at the end of Route 1 will still trigger the end demo dialogue and reset the game
* Storing Pokémon in the PC will corrupt them over time
* > _Not exactly sure what causes them to corrupt so save states and limited usage of PC is recommended (likely either having too many mon in the PC or saving the game with the start menu and loading from the continue button on the title screen but could be other things too)_

## Minor:
* Nanami's dialogue incorrectly states that she is giving you 6 PokéBalls because the items that she gives you are a temporary workaround for the lack of functional shop
* Rival battle has grammatical error during the intro text
* Currently no way of acquiring more items besides the items that the player receives from Nanami after defeating their Rival.
* Start menu does not update along with the story flags being achieved
* Title screen menu does not update along with existing/missing save data

## Debug Cut Bugs:
* Can cut tall grass but doesn't seem to remove the wild encounter chance
* Cannot walk on tile where the cut tree was unless you step away and walk back
* > _This is risky since the tree will reset if you are unlucky and get in a wild encounter after cutting the tree as it will reset upon battle exit_
* Doesn't work in Old Town for some reason so will have to look into that
* > _Likely related to map data so might be able to fix when I unblock more blocked off map areas and maybe make connections between water bridges that used to be for ship travel_