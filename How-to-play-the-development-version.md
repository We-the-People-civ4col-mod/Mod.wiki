This guide will tell you how to download, compile, play and update the development version.

First of all, a git client is needed. Any git client can be used, but this guide will assume [smartGIT](https://www.syntevo.com/smartgit/) because experience tells that it's the client where inexperienced git users have the fewest problems. Also it's free for non-commercial use.


***

In Colonization (next to Colonization.exe), you should have or create a folder called MODS.

Use git to clone https://github.com/We-the-People-civ4col-mod/Mod.git (hotkey control+shift+O)
Place it in MODS/We-The-People

Select the branch "New Hope" or switch to it using the branch selector in the bottom left.

***

1. Go into MODS/We-The-People/Project Files.
2. Double click on Get Compiler.bat
3. This will install the compiler.
4. If needed, it will tell you how to install strawberry perl as well as opening the download URL in the default browser.
5. Once perl is installed, double click compile.pl to compile

***

This gives the option of 6 different ways to compile the DLL. Typing help will explain the difference between each of them.
In general mainly two of them are interesting:
(2) Dynamic Release: a decently optimized DLL, which is fast to compile and adapts to xml changes
(6) Hardcoded Final Release: slow to compile, needs recompilation for xml changes, but is optimized to the fastest possible gameplay

People generally use 2, through if you plan to play for hours without altering anything in xml, 6 might be better.

How much slower (6) is depends on your CPU, but you can likely expect something like 5-7 times slower, which means it might take like 3 minutes extra. The extra compile time doesn't really matter if you compile once and then play for hours, but if you want to change xml settings and then restart the game to see the result over and you do that multiple times in a row, it quickly adds up. This is one of the reasons why there are multiple options for compiling the DLL rather than just "the best".

***

Once the DLL is compiled, the game can be played normally.

compile.pl is able to create a shortcut to starting the game directly in the mod. This is created with the command "bat" as it creates a bat file rather than a standard windows shortcut. This bat file will compile the DLL if needed and then start the game in the mod.

***

###  Updating to get the latest changes

1. Use smartGIT to pull (changes)
2. Compile a new DLL
3. Play

Step 2 can be skipped if the bat file is used to start the game, making it way more convenient.