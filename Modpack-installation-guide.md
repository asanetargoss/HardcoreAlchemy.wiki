This is a guide for how to install the Hardcore Alchemy pack for people who are less familiar with MultiMC, or are having issues immediately upon installing the pack.

### Why MultiMC?
MultiMC, unlike the Twitch launcher, runs on Windows, Mac, and Linux. Also, unlike the Twitch launcher, MultiMC allows me to distribute custom versions of mods, which is very important for my modpack. It's also just a great open source launcher.

## Installation/Upgrade Guide

1. **Install [MultiMC](https://multimc.org/)** if you don't have it already.
1. **Launch [MultiMC](https://multimc.org/)**. If you are using Windows 10 and have a dedicated GPU, you should right click the application icon, mouse over "Run with graphics processor," and select the best option (generally Nvidia or AMD) to make sure you are getting the best performance (this is because Windows 10 does not recognize MultiMC as game software)
1. **Download [the latest version of the modpack zip folder](http://www.mediafire.com/folder/40lrsu9bnra03/Hardcore_Alchemy_Modpack)**
2. **Get Foamfix [from the same folder](http://www.mediafire.com/folder/40lrsu9bnra03/Hardcore_Alchemy_Modpack)** you downloaded the modpack, download the latest version of FoamFix (this is to comply with FoamFix's GPL license)
2. **Import the modpack** zip file into MultiMC. This is done by clicking "Add Instance" in the upper left corner of the MultiMC window and selecting the import option. A new instance icon will appear labeled with "Hardcore Alchemy" plus the version number
2. **Now we're going to add FoamFix to the instance.** Right-click the new instance icon and click "Instance Folder" to get access to the instance folder
2. From the instance folder, open the minecraft/ folder
3. From the minecraft/ folder, copy FoamFix into the mods/ folder
4. **If you are upgrading**, copy your saves/ folder from the minecraft/ folder of your old instance (you will probably also want to copy over options.txt to keep your keybindings, and the screenshots/ and backups/ folders according to your personal preference.)
4. **Launch the pack**, by double-clicking on the modpack instance icon. You're off!

## Having issues?

### Only 4 GB RAM/Weaker computer
Please note, that while it is perfectly fine to run this modpack on a 4GB RAM system (tested on Windows 7), performance will vary greatly depending on your GPU/CPU
* First of all, make sure you've installed the FoamFix mod! FoamFix is needed to run the mod correctly at the given memory setting. It's available in [the same folder as the modpack downloads](http://www.mediafire.com/folder/40lrsu9bnra03/Hardcore_Alchemy_Modpack)
* If you have only 4GB RAM and the pack freezes at the loading screen, you can safely decrease the memory allocation to 1.8, possibly lower. To do this, right click on the instance, click "Edit Instance," click "Settings," and reduce the maximum memory allocation.
* If you did everything above, but the game is laggy, try decreasing your render distance to 5.

### Good computer but bad framerate
* If you have a new computer but are having framerate issues (framerate seems lower than the FPS counter), you can address this by disabling mipmapping or increasing FPS to 50% above screen refresh rate.

### Multiplayer
* Development is focused on singleplayer for now, sorry! But feel free to report the bugs to the Hardcore Alchemy issue tracker.