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
At 4GB RAM, whether or not you can run the pack will depend on your GPU, and how lightweight your operating system is. Some systems will run the pack just fine, but others will not (for example: Windows 8+). For computers with more RAM, your experience will be affected by your framerate, which is affected by your CPU and GPU.
* First of all, make sure you've installed the FoamFix mod! FoamFix reduces RAM usage and improves performance. It's available in [the same folder as the modpack downloads](http://www.mediafire.com/folder/40lrsu9bnra03/Hardcore_Alchemy_Modpack)
* Make sure you are running MultiMC with your dedicated GPU if you have one, as described in the installation instructions. This will also decrease RAM usage (provided the GPU has dedicated memory), increasing the likelihood older systems will be able to run the pack, and will greatly improve performance.
* If you have only 4GB RAM, have attempted the above, and the pack still freezes at the loading screen, right click on the instance, click "Edit Instance," click "Settings," and reduce the maximum memory allocation to approximately 1.8. Please note that the pack may crash during loading at this low memory setting. If this happens, all is well and you can simply relaunch the pack. Once you are at the menu screen, the pack should be stable.
* If you are able to load the pack, but the game is laggy, try decreasing your render distance to 5. Other settings to try include changing fancy graphics to fast, and disabling clouds.
* If you are on a laptop, lowering your FPS down to 40 or 30 may also improve framerate overall, as it will reduce overheating.

### Good computer but bad framerate
If your computer has at least 8GB RAM, a quad core CPU, and a dedicated GPU, it's likely considered a "good computer" by this modpack's standards, and should in principle be able to run the modpack smoothly. But if you run into performance issues, there are still ways to improve framerate:
* Make sure you've installed the FoamFix mod from [the modpack downloads folder](http://www.mediafire.com/folder/40lrsu9bnra03/Hardcore_Alchemy_Modpack).
* Make sure you are running MultiMC with your dedicated GPU if you have one, as described in the installation instructions.
* If you are having framerate issues (framerate seems lower than the FPS counter in F3 mode), you can address this by setting mipmapping to 0. Please note that if you change the mipmap setting, Minecraft will freeze for a minute or two to update the graphics. Your mipmap setting will stay next time you launch the game. Another option: if you have lowered your FPS, increasing it to 90+ may provide a smoother experience.

### General performance advice
* If you are on a laptop, make sure it is plugged in to the charger and that the cooling vents are unobstructed.
* Allocating more RAM than the default will not improve performance if you are using the default settings.

### Multiplayer
* Development is focused on singleplayer for now, sorry! But feel free to report the bugs to the Hardcore Alchemy issue tracker.