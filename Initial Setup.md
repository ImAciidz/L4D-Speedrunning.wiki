# Initial Setup Guide

## ⚠ IMPORTANT INFO - READ ⚠
* **You can not and will not be VAC banned for using an old version.**
* **The old versions we supply are not downpatches of the live Steam version**. They are entirely separate installations of the game.
* In order to play an old version, **you must own the respective game on Steam** (L4D1 or 2, depending on which you intend to play)
* However, **you *do not* need the latest Steam version installed** to play an old version.
* Total space used by all relevant old versions is approximately 100 GB.
    * In the future, a unified package will exist that only takes up maybe 20 GB for all old versions.

## Basic Install

1. Download/install 7-Zip: [Ninite (one click installer)](ninite.com/7zip) | [7-Zip.org](7-zip.org)
2. Download your desired old version from #old-version-downloads in the Discord (refer to the [Old Version Table](https://github.com/ImAciidz/L4D-Speedrunning/wiki/Old-Versions) for info on what each version is useful for).
    * Most people will be interested in 2.0.0.0 or 2.0.4.5.
3. Once downloaded, right click on the archive and hover over 7-zip in the context menu. From here, click on ``Extract to...`` or ``Extract here``, depending on where you want the game to be located. Avoid putting the game in a location such as the root of your OS drive. 
4. Once extraction is complete, use ``run.bat`` to launch the game. **THIS IS REQUIRED FOR 2.0.2.7-2.0.9.1** (and the versions in between those). If you don't use the ``run.bat`` file for these versions, **Steam will break.** In the event you accidentally do this, just restart Steam and other games should work again (you will likely get a "Steam is not running" error otherwise).

## Raw Input
* Any version below 2.0.5.6 does not have the ``m_rawinput`` cvar, so all old versions (even those with the cvar) are bundled with [RInput 1.44](https://github.com/VolsandJezuz/Rinput-Library/releases/tag/v1.44). This can be enabled/disabled by opening run.bat with a text editor - go to where it says ``set raw_mouse=yes`` (or ``no``), replace ``yes`` with ``no`` (or opposite), then save the file.
* RInput can be flagged by your AV as unsafe, so you may have to make an exception for it to prevent it from being deleted.

## Launch Options
* The simplest way to edit/add launch options for the old versions is to use the included ``game-params.txt`` file, located in the base folder of the game install. 
* You can either put everything on the same line, or put each launch option on separate lines. 
* I would at minimum suggest you use ``-novid``, which automatically skips the Valve intro videos at the start.
* Additionally, I'd also suggest ``-lv`` and ``-high``. 
    * ``-lv`` puts the game into low violence mode, which makes infected bodies disappear shortly after dying, and disables gore. People on weaker systems should get higher performance with this enabled. Also just generally improves visibility during horde situations.
        * ``-lv`` also allows you to literally delete a witch by blowing it up with any explosive. Very useful for Expert Realism, works on any version of the game.
    * ``-high`` forces the game into high priority mode which should help performance as well. For me, L4D1 v1.0 was unplayable without it.

## Video Settings
* Be aware that on versions we host that are older than 2.1.4.7, many people face a bug where multicore rendering gets turned off on startup. There is presently no workaround.
* Additionally, any time you change video settings on these versions, chances are after you confirm the changes you'll have to go back into the options menu and re-enable multicore rendering.
    * Performance will suffer drastically if you don't have it enabled.

## Autoexec/Config/Campaign Cyclers
* See wiki page on [[Autoexecs|Autoexecs]] and [[Campaign Cyclers|Campaign-Cyclers]].
* You will definitely want to set up an autoexec.



## Troubleshooting
* TODO (Steam is not running, game exe deleting inexplicably, etc)