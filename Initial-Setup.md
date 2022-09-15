# Initial Setup Guide
# AS OF SEPTEMBER 2022 THIS IS VERY OUTDATED. CHECK OUT THIS VIDEO INSTEAD WHICH IS SLIGHTLY OUTDATED, BUT IS PRETTY MUCH FINE: https://youtu.be/UcTJUwP_g-U
## ⚠ IMPORTANT INFO - READ ⚠
* **Read everything on this page. Most, if not all common questions will be answered.**
* **You can not and will not be VAC banned for using an old version.**
* **The old versions we supply are not downpatches of the live Steam version**. They are entirely separate installations of the game.
* In order to play an old version, **you must own the respective game on Steam** (L4D1 or 2, depending on which you intend to play)
* However, **you *do not* need the latest Steam version installed** to play an old version.
* Total space used by all relevant old versions is approximately 100 GB.
    * In the future, a unified package will exist that only takes up maybe 20 GB for all old versions.

## Basic Install

1. Download/install 7-Zip: [Ninite (one click installer)](https://ninite.com/7zip) | [7-Zip.org](https://7-zip.org)
2. Download your desired old version from #old-version-downloads in the Discord (refer to the [Old Version Table](https://github.com/ImAciidz/L4D-Speedrunning/wiki/Old-Versions) for info on what each version is useful for).
    * Most people will be interested in 2.0.0.0 or 2.0.4.5.
3. Once downloaded, right click on the archive and hover over 7-zip in the context menu. From here, click on ``Extract to...`` or ``Extract here``, depending on where you want the game to be located. Avoid putting the game in a location such as the root of your OS drive. 
4. Once extraction is complete, use ``run.bat`` to launch the game. **THIS IS REQUIRED FOR 2.0.2.7-2.0.9.1** (and the versions in between those). If you don't use the ``run.bat`` file for these versions, **Steam will break.** In the event you accidentally do this, just restart Steam and other games should work again (you will likely get a "Steam is not running" error otherwise).

## Video Settings
* DO NOT USE HIGH OR VERY HIGH SHADERS.
    * High/very high shaders adds extra foliage to Swamp Fever which is just really stupid and makes it harder to see
    * High/very high also just generally makes it harder to see finer details in the distance, especially when you take adrenaline
* **IMPORTANT**: ENSURE MULTICORE RENDERING IS ENABLED ON EVERY STARTUP: Be aware that on all versions we host that are older than 2.1.4.7, many people face a bug where multicore rendering gets turned off on startup, or when you change video settings.
    * It is suspected that playing on all lowest settings causes this, so try using all medium settings at minimum to see if the bug goes away for you.
    * Additionally, any time you change video settings on these versions, chances are after you confirm the changes you'll have to go back into the options menu and re-enable multicore rendering.
        * Performance will suffer drastically if you don't have it enabled.
* TODO: Add image of ideal graphics settings, NO HIGH SHADERS

## Autoexec/Binds/Config/Campaign Cyclers
* See wiki pages on [[Autoexecs|Autoexecs]] and [[Campaign Cyclers|Campaign-Cyclers]].
* You will definitely want to set up a basic autoexec at minimum.

## Launch Options
* The simplest way to edit/add launch options for the old versions is to use the included ``game-params.txt`` file, located in the base folder of the game install. 
* You can either put everything on the same line, or put each launch option on separate lines. 
* I would at minimum suggest you use ``-novid``, which automatically skips the Valve intro videos at the start.
* Additionally, I'd also suggest ``-lv`` and ``-high``. 
    * ``-lv`` puts the game into low violence mode, which makes infected bodies disappear shortly after dying, and disables gore. People on weaker systems should get higher performance with this enabled. Also just generally improves visibility during horde situations.
        * ``-lv`` also allows you to literally delete a witch by blowing it up with any explosive. Very useful for Expert Realism, works on any version of the game.
    * ``-high`` forces the game into high priority mode which should help performance as well. For me, L4D1 v1.0 was unplayable without it.

## Steam Cloud
* Like every source game, your controls/binds are synced between computers automatically through Steam cloud.
* However, this comes with the consequence that your controls and binds are synced between old versions and the newest Steam version as well.
* This is annoying because you don't really want to accidentally hit dumb speedrun binds when playing casual/versus on the newest Steam version.
    * You can fix this by either setting up specific binds/unbinds per version in your autoexecs, or just simply turn off the "sync through Steam cloud" in the options menu of the old version. 

## Raw Input
* Any version below 2.0.5.6 does not have the ``m_rawinput`` cvar, so for versions older than that, it is suggested to add RInput (injectable raw input).
* Downloads (IT IS VITAL THAT YOU SELECT THE CORRECT ONE FOR THE VERSION YOU ARE USING) 
    * [For 2.0.0.0 and 2.0.1.2](https://cdn.discordapp.com/attachments/730129286047989760/877842146126872646/rinput-2000-2012-2147-2203-newest.zip)
    * [For 2.0.2.7 and 2.0.4.5](https://cdn.discordapp.com/attachments/730129286047989760/877840755429871647/rinput-2027-2045-2063-2075-2091.zip)
    * [For any L4D1 version](https://cdn.discordapp.com/attachments/730129286047989760/892608491091546122/rinput-l4d1-any-version.zip)
* Simply extract files to the base folder of the desired L4D version (you will overwrite the original run.bat).
* NOTE: The first one can be used on 2.1.4.7/2.2.0.3/Newest as well if you wanted to for some reason. Same goes for the second - it will work on 2.0.6.3/2.0.7.5/2.0.9.1.
* IF YOU USE THE WRONG ONE, you risk temporarily breaking your Steam until you restart Steam/your computer.
* If for some reason you want to turn off RInput, open run.bat with a text editor - go to where it says ``set raw_mouse=yes``, replace ``yes`` with ``no``, then save the file.
* RInput can be flagged by your AV as unsafe, so you may have to make an exception for it to prevent it from being deleted.

## Adding old verions to your Steam library for ease of launching
1. In the bottom left of the library in Steam, click ``Add a game``
2. From here, click ``Add a Non-Steam Game...``
3. Navigate to your old version folder and select left4dead2.exe (however, you are not done).
4. **THIS IS IMPORTANT** - Right click on the new entry in your Steam Library, and click on properties. From here, you must change the target from ``left4dead2.exe`` to ``run.bat``
5. After this, you're done, but if you want the L4D2 icon, click on the cmd/terminal icon in this properties window and select left4dead2.exe, and this should correct the icon.

## Syncing your addons folder between Newest/2.2.0.3/2.1.4.7 to prevent mass duplication of files and wasting of space
* Unfortunately because this game is dumb, there is no way to forcefully disable  the Steam workshop.
* As a result, any of the old versions with workshop support will automatically redownload all of your workshop addons, which can end up using a lot of space.
* So, here's how to sync/mirror the addons folder between each of these versions:
    * If you are familiar with the mklink command, you can do this yourself (just create junctions from the original addons folder in your Steam Newest installation of the game)
    * [Video tutorial for the confused](https://www.youtube.com/watch?v=b68G90zfuQA)
    * First, head to [this page](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html#download)
    * Download the link shell extension for "All Windows 64", and run the installer
    * You may need to reboot your computer for it to begin working
    * Now, when you right click on a folder, you should now have an option to ``Pick Link Source``
    * If so, navigate to where your addons folder for your newest Steam install of the game is located (in ``Left 4 Dead 2\left4dead2``)
    * Then, right click on the addons folder, and hit ``Pick Link Source``
    * Now, go to where the addons folder is located on your 2.1.4.7/2.2.0.3 install and delete the addons folder.
    * Then, right click in the open space, and do ``Drop As --> Junction``.
    * Now, if you click on this addons "folder", you should see all of your workshop content in the ``workshop`` folder and such.
    * Lastly, you can sync the ``addonlist.txt`` file (which determines what addons are enabled/disabled) between versions using the same process, except you'll have to select Symbolic Link when dropping the file.

## Troubleshooting
Not a comprehensive list of issues, but here they are:
* Game is running in insecure mode - prevents you from joining any matches
    * Close game, remove launch option ``-insecure`` if you have it and add ``-Steam``, then restart game.
* Game is extremely dark
    * This is a bug that is commonly experienced on integrated Intel graphics
    * The fix is to add ``"setting.mat_tonemapping_occlusion_use_stencil" "1"`` to ``video.txt``, located in ``Left 4 Dead 2\left4dead2\cfg``
    * You may need to set the file to read-only in properties, and this may not work on old versions such as 2.0.0.0
* Steam is not running
    * Restart Steam.
        * May need to restart a few times for good measure
    * If restarting Steam doesn't work, you may need to clear some Steam related registry entries (TODO: Image/explanation) 
    * Make sure you are using run.bat to start the game (required for versions 2.0.2.7-2.0.9.1, inclusive)
    * Make sure you actually own the game you're trying to play
    * This problem can also be caused by cracked games breaking your Steam
* Game crashes on startup/``left4dead2.exe`` is deleting itself
    * This only seems to happen to some people on 2.0.0.0
    * First, make sure the game folder is excluded in your antivirus.
        * Grab the exe again from the archive (or ask someone in the Discord to send it to you)
    * If you replace the .exe from the archive and it still happens, take the .exe from your newest Steam install and place it in the 2.0.0.0 folder. After this, the problem should be solved
* Bad performance
    * Ensure multicore rendering is enabled.
        * You may need to enable it on every startup for 2.0.9.1 and below
    * Use medium or lower settings, ensure antialiasing is disabled
    * Add -high to your launch options (explained above on this page)

