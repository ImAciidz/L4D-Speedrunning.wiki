# Campaign Cycler Usage Tutorial (and links!)

[VIDEO TUTORIAL IF YOU'RE CONFUSED](https://youtu.be/B_vcKiqrufQ) (AS OF 3/2022 - THIS IS OUTDATED, READ [BELOW](#2022-mikes-cycler-generator))

This page should cover everything in the video, plus more. If you're confused about something, ask in [the speedrunning Discord](https://discord.com/invite/JAUCEJmm2H).

Please see the [routing](https://github.com/ImAciidz/L4D-Speedrunning/wiki/Fullgame-Routing) page for explanations on the campaign orders; if I put them on this page it would be too cluttered.

**Downloads for the premade cyclers are in the "releases" section on the GitHub repo itself.**

**2022 note: I will likely do a complete refactor of this page in the future if campaign cyclers get built into SST or mike's cycler generator gets support for specifying map command/disconnect, and/or L4D1.**

# What is a campaign cycler?
A campaign cycler is used to vote to the next campaign in a multi-campaign run. 

The basic idea is that you press a single key when you're about to enter the escape vehicle and a vote to change to the next campaign in your pre-determined order is created. With this, we are able to make tricks like bot kicking via the Dark Carnival finale persist into the other campaigns in the run, and it's also just the best way to change campaigns (in most cases), as pausing/menuing is timed and it's cleaner than having each individual campaign bound to different keys.

**If you accidentally vote too early and the finale cutscene is not triggered, the run is invalid.**

## ``callvote`` command versus ``map`` command
Depending on the category, you might use the ``map`` command in place of ``callvote`` for some (or all) of the campaigns. The reasons for this (and examples of it in the routing) are outlined below, and is explained in further detail on the campaign [Routing](https://github.com/ImAciidz/L4D-Speedrunning/wiki/Fullgame-Routing) page.

**When using a map command to change campaigns, make sure it happens after the finale cutscene is triggered (all HUD elements disappear), or you will invalidate the run as the campaign won't count as completed if you do it before.**

# (2022) Mike's Cycler Generator

As of 2022, most of the information in this page is a bit outdated because of [Mike's campaign cycler generator](https://mikes.software/l4d2cfg). Unless you are running L4D1 or All Campaigns Legacy Solo, I strongly advise you just use this website for your cycler needs as it is far less confusing and makes it much easier to re-arrange your campaign order.

To use this, simply drag the campaigns around until you have your desired order (or use one of the presets at the top of the page). Once that's done, at the bottom of the page you can click "save it". After that, follow the instructions below to put it in the correct location and make it automatically load. The instructions for binding the cycler functions to keys are also below.

# How to install/use
Once you've downloaded a cycler from releases, navigate to your game installation folder and place it in the ``cfg`` folder: for L4D2 - ``Left 4 Dead 2\left4dead2\cfg`` - or for L4D1 - ``Left 4 Dead\left4dead\cfg``. If your version's base folder is named differently or capitalized differently, that is fine. You will not have to create any folders for this, they will already exist. If they're not there, you're clearly not looking in the right place.

Once you've put it in there, at the top of the explorer window, click "View" and check "Enable File Extensions". Once you do that, you should be able to see that basically everything in the cfg folder has ``.cfg`` appended to it. 

If you haven't already, create a file called ``autoexec.cfg`` (MAKE SURE FILE EXTENSIONS ARE ENABLED, OTHERWISE THIS WILL NOT WORK). Open this file in a text editor, and add ``exec CyclerFilenameHere`` where ``CyclerFilenameHere`` is the name of the .cfg file you placed in this folder (you do not have to write .cfg at the end, the game will assume .cfg by default.) After this, save and close the autoexec file. This will make the game load the cycler into memory every time the game starts up (this saves you from having to do it manually).

## Binding the cycler functions to keys

**For a cycler generated from mike's website:** In the developer console, you'll want to bind the following commands: `cycler_callvote`, `cycler_next`, `cycler_prev`, and `cycler_reset`, all to separate keys. Technically you can get away with just `cycler_callvote` and `cycler_reset`, but `cycler_next` and `cycler_prev` are for manually switching which campaign you're set to vote to in case you accidentally press the `cycler_callvote` bind twice, or maybe you forgot to run `cycler_reset` before doing another run.

For example: if you wanted to bind "b" to `cycler_callvote`, you'd write the following in console: `bind b cycler_callvote`

I would suggest binding `cycler_callvote` to something that is easy to hit while moving, but not something that you would possibly accidentally hit (as that would kill your run). Additionally, make sure that whatever you bind the reset function to isn't something that you will accidentally hit.

**For the premade cyclers:** Open the cycler you downloaded in a text editor and scroll to the bottom. At the bare minimum, you need to bind the first two aliases listed.
 1. The first alias votes for the next campaign, and then advances the cycler so the vote for the campaign after is ready. 
 2. The second alias votes for the campaign you start the run on, and sets the vote key back to the second campaign (**this is for resetting a run**). 
 3. The last two aliases are for if you want to move a step forward or backward in the vote arrangement, so that you can go out of order or correct a mistake. **It is strongly recommended you bind these as well so that you can't kill your run like this.**

To bind these, simply remove the // in front of the line, and replace YOURKEYHERE with a key of choice. For the vote alias (1st one), pick something that is accessible but not something you're going to accidentally hit. For the reset bind, pick something that is impossible to accidentally hit. For the last two, you should also pick something you're not going accidentally hit. 

## Important note for the next/previous aliases:

It will print something in chat every time you press the bind. However, chat has a cooldown, so if you repeatedly hit the key too fast, it will look like it's skipping. It's not actually skipping/eating your inputs at all, so beware that you might end up trolling yourself because this.

Additionally, if you vote to the wrong campaign, just vote again until you're on the correct one (or play and ruin the golds on your splits, your choice.)

# How to edit the order of a cycler

### NOTE: If you're using a cycler generated from mike's website, then you should just generate a new one with the desired order instead of manually editing it.

For premade cyclers: In this case, I'll pretend the cycler you want to edit the order of is for main campaigns. Let's say the order goes like this:

```
alias Campaign01 DarkCarnival;	alias Campaign01Say "say Dark Carnival selected"
alias Campaign02 TheParish;	alias Campaign02Say "say The Parish selected"
alias Campaign03 DeadCenter;	alias Campaign03Say "say Dead Center selected"
alias Campaign04 HardRain;	alias Campaign04Say "say Hard Rain selected"
alias Campaign05 SwampFever;	alias Campaign05Say "say Swamp Fever selected"
```

Let's then say you want to make it so that Hard Rain is 5th, and Swamp Fever is 4th instead.

To make Hard Rain 5th and Swamp Fever 4th, simply change the number attached to ``Campaign04`` and ``Campaign04Say`` to ``05``, and vice versa for the one that was originally 05 to 04. It would look like this afterward: 
```
alias Campaign01 DarkCarnival;	alias Campaign01Say "say Dark Carnival selected"
alias Campaign02 TheParish;	alias Campaign02Say "say The Parish selected"
alias Campaign03 DeadCenter;	alias Campaign03Say "say Dead Center selected"
alias Campaign05 HardRain;	alias Campaign05Say "say Hard Rain selected"
alias Campaign04 SwampFever;	alias Campaign04Say "say Swamp Fever selected"
```

Do not touch the other aliases with numbers in the name (like ``Campaign01Next`` and such, below the ones shown in the code block), they need to stay the same. Make sure to save the file afterward. 

You can move the lines around so the numeric order is restored, but it won't make a difference functionality wise.

If you already have the game open, just write ``exec Cycler`` in the console, replacing ``Cycler`` with the actual name of the file (the console can autofill for you if you press tab/arrow keys), or just exec autoexec again if you put the ``exec Cycler`` line in there.

# Cycler Links - L4D2

### **Main Campaigns**

| Order 1       | Order 2       | Order 3       |
|---------------|---------------|---------------|
| Dark Carnival | Swamp Fever   | Dead Center   |
| The Parish    | Dead Center   | Swamp Fever   |
| Dead Center   | Dark Carnival | Dark Carnival |
| Swamp Fever   | Hard Rain     | Hard Rain     |
| Hard Rain     | The Parish    | The Parish    |

Check out the [Routing](https://github.com/ImAciidz/L4D-Speedrunning/wiki/Fullgame-Routing) page to understand the differences between these orders, and help figure out which one is "best" for you (it's pretty important).

Check releases for downloads.

### **All Campaigns Legacy (13)**

**READ**: These cyclers are intended for use on versions of the game where votes are limited in singleplayer, and realism is faster for the L4D1 finales (no longer the case after The Last Stand update). Unless you are specifically running this category, you should not bother with these cyclers for newest, as they will do you far more harm than good. Please read the [Routing](https://github.com/ImAciidz/L4D-Speedrunning/wiki/Fullgame-Routing) page about why we need to use some map commands for this category.

| Order 1                                | Order 2                                | Order 3                                |
|----------------------------------------|----------------------------------------|----------------------------------------|
| The Passing                            | The Passing                            | Swamp Fever                            |
| Dead Center (disconnect, menuing)      | Dead Center (disconnect, menuing)      | The Passing (disconnect, menuing)      |
| Dark Carnival (map command to Realism) | Swamp Fever (map command)              | Dead Center (disconnect, menuing)      |
| The Sacrifice (vote)                   | Dark Carnival (map command to Realism) | Dark Carnival (map command to Realism) |
| Crash Course                           | The Sacrifice (vote)                   | The Sacrifice (vote)                   |
| The Parish                             | Crash Course                           | Crash Course                           |
| No Mercy                               | The Parish                             | The Parish                             |
| Hard Rain                              | No Mercy                               | No Mercy                               |
| Cold Stream                            | Hard Rain                              | Hard Rain                              |
| Death Toll                             | Cold Stream                            | Cold Stream                            |
| Blood Harvest                          | Death Toll                             | Death Toll                             |
| Dead Air                               | Blood Harvest                          | Blood Harvest                          |
| Swamp Fever (map command to Coop)      | Dead Air                               | Dead Air                               |

For example, in order 1,  you would wait for the escape cutscene to trigger on The Passing 1 finale, and then hit the vote key, which will disconnect you and then you menu to singleplayer Dead Center. Same kind of logic applies to all of the other ones. Where it says (vote), you vote there and continue using votes to the end of the run (or unless otherwise stated). Again, check out [Routing](https://github.com/ImAciidz/L4D-Speedrunning/wiki/Fullgame-Routing) to understand *why* this is the way it is.

Check releases for downloads.

### **All Campaigns (14 - with The Last Stand)**

For this category, the order can be whatever you want it to be. Dead Air is recommended as first or second due to skipping the Crane event on map 2 being a pretty large timesave, but also being fairly difficult to do. Check [Routing](https://github.com/ImAciidz/L4D-Speedrunning/wiki/Fullgame-Routing) for deeper explanations and more information.

| Order 1 (failzz 2:29:43) | Order 2 (Vogeltek 2:29:xx choke)   | Order 3 (Vogeltek 2:38 FWR)   |
|--------------------------|------------------------------------|-------------------------------|
| The Passing              | Dead Air                           | The Passing                   |
| Dead Air                 | The Passing                        | No Mercy                      |
| Dead Center              | Dead Center                        | The Sacrifice                 |
| The Parish               | The Parish                         | Dead Center                   |
| Cold Stream              | Cold Stream                        | Dark Carnival                 |
| Crash Course             | Crash Course                       | The Last Stand                |
| Dark Carnival            | Dark Carnival                      | The Parish                    |
| No Mercy                 | No Mercy                           | Swamp Fever                   |
| Hard Rain                | Hard Rain                          | Crash Course                  |
| Swamp Fever              | Swamp Fever                        | Hard Rain                     |
| Death Toll               | Death Toll                         | Cold Stream                   |
| The Sacrifice            | The Sacrifice                      | Death Toll                    |
| Blood Harvest            | Blood Harvest                      | Blood Harvest                 |
| The Last Stand           | The Last Stand                     | Dead Air                      |

Check releases for downloads.

# Cycler Links - L4D1

### Original Campaigns

**READ: THE ORIGINAL CAMPAIGNS CYCLERS USE MAP COMMANDS, NOT VOTES. DON'T ACCIDENTALLY INVALIDATE YOUR RUNS BECAUSE YOU HIT THE BIND AS IF IT WAS A VOTE AND END UP FAILING TO COMPLETE THE CAMPAIGN.**

**ADDITIONALLY, THERE IS AN EXTRA ALIAS INCLUDED, CALLED ``CampaignCurrent``. THIS WILL RESTART THE CAMPAIGN IF THE CUTSCENE SKIP FAILS. HIGHLY RECOMMENDED TO HAVE THIS BOUND!**

These cyclers use map commands exclusively instead of votes because on version 1.0.0.5 of L4D1, cutscenes can be skipped by using the map command to start a campaign and you save a considerable amount of time by doing so. Read the [routing](https://github.com/ImAciidz/L4D-Speedrunning/wiki/Fullgame-Routing) page to understand the differences between these orders.

| Order 1 (Vogeltek 40:27) | Order 2 (failzz 40:42) |
|----------------------------|------------------------|
| No Mercy                   | Death Toll             |
| Death Toll                 | Blood Harvest          |
| Blood Harvest              | No Mercy               |
| Dead Air                   | Dead Air               |

### All Campaigns

These cyclers will use votes, as there is no advantage to using map command over votes on any version that has all 6 campaigns included. You can replace the votes with map commands if you want to, though.

Read the [routing](https://github.com/ImAciidz/L4D-Speedrunning/wiki/Fullgame-Routing) page to understand the differences between these orders.

| Order 1 (Vogeltek 55:30) | Order 2 (failzz 56:46) |
|----------------------------|------------------------|
| The Sacrifice              | The Sacrifice          |
| No Mercy                   | Crash Course           |
| Death Toll                 | Blood Harvest          |
| Dead Air                   | Dead Air               |
| Crash Course               | Death Toll             |
| Blood Harvest              | No Mercy               |