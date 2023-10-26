One annoying issue with savegames in bug reports is that in order to load it, you have to name your mod precisely the same as the user named his mod. Some users rename their mods, which is why it's nice to know how to correct the savegame without renaming your mod.

It's actually really simple. The path to the mod is in plain text at the start of the savegame. Open the savegame in a hex editor 
- I use [HxD](https://mh-nexus.de/en/hxd/).
- There is also a Notepad++ plugin aplty named Hex-Editor, which gives you the required editing capacity

Set the editor to overwrite. 8 bytes into the savegame it says `Mods\name\`. Change the name to the mod you want to use and remember to finish the string with 0x00. That's it. Now the savegame is hardcoded to load with another mod name.

Tip: use a backup. Being able to try multiple times is nice the day you suddenly need to use more than one attempt.

## Notepad++ illustrated guide


![image](https://github.com/We-the-People-civ4col-mod/Mod/assets/7459821/f9fec71b-6ff9-4ce3-9d62-fc2ffd7d24c6)

![image](https://github.com/We-the-People-civ4col-mod/Mod/assets/7459821/82c01b1f-6ce8-4782-9244-794c95ca1df0)

![image](https://github.com/We-the-People-civ4col-mod/Mod/assets/7459821/e75a991b-fb0d-4be9-9080-165c1e87be29)

