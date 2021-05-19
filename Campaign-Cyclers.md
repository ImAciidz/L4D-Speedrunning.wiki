# Campaign Cycler Usage Tutorial (and links!)

[VIDEO TUTORIAL IF YOU'RE CONFUSED](https://youtu.be/B_vcKiqrufQ)

This page should cover everything in the video, plus more. If you're confused about something, ask in [the Discord](https://discord.com/invite/JAUCEJmm2H).

Downloads are at the bottom of the page.

# What is a campaign cycler?
A campaign cycler is used to vote to the next campaign in a multi-campaign run. 

The basic idea is that you press a single key when you're about to enter the escape vehicle and a vote for the next campaign in your pre-determined order is created. With this, we are able to make tricks like bot kicking via the Dark Carnival finale persist into the next campaign, and it's also just the best way to change campaigns, as pausing/menuing is timed and it's cleaner than having each individual campaign bound to different keys.

## ``callvote`` command versus ``map`` command
Depending on the category, you might use the ``map`` command in place of ``callvote`` for some (or all) of the campaigns. The reasons for this (and examples of it in the routing) will be explained below, along with cyclers that implement this.

# How to install/use
Once you've downloaded a cycler from below, navigate to your game installation folder and place it in the ``cfg`` folder: for L4D2 - ``Left 4 Dead 2\left4dead2\cfg`` - or for L4D1 - ``Left 4 Dead\left4dead\cfg``. If your version's base folder is named differently or capitalized differently, that is fine. Please don't ask in discord if that's okay, because it is. You will not have to create any folders for this, they will already exist. If they're not there, you're clearly not looking in the right place.

Once you've put it in there, at the top of the explorer window, click "View" and check "Enable File Extensions". Once you do that, you should be able to see that basically everything in the cfg folder has ``.cfg`` appended to it. 

If you haven't already, create a file called ``autoexec.cfg`` (MAKE SURE FILE EXTENSIONS ARE ENABLED, OTHERWISE THIS WILL NOT WORK). Open this file in a text editor, and add ``exec CyclerFilenameHere`` where ``CyclerFilenameHere`` is the name of the .cfg file you placed in this folder (you do not have to write .cfg at the end, the game will assume .cfg by default.) After this, save and close the autoexec file. This will make the game load the cycler into memory every time the game starts up (this saves you from having to do it manually).

Open the cycler you downloaded in a text editor and scroll to the bottom. At the bare minimum, you need to bind the first two aliases listed.
 1. The first alias votes for the next campaign, and then advances the cycler so the vote for the campaign after is ready. 
 2. The second alias votes for the campaign you start the run on, and sets the vote key back to the second campaign (**this is for resetting a run**). 
 3. The last two aliases are for if you want to move a step forward or backward in the vote arrangement, so that you can go out of order or correct a mistake.

**To bind these actions to a key**, simply remove the // in front of the line, and replace YOURKEYHERE with a key of choice. For the vote alias (1st one), pick something that is accessible but not something you're going to accidentally hit. For the reset bind, pick something that is impossible to accidentally hit. For the other two, you should also pick something you're not gonna accidentally hit, in case you don't notice that you did. 

If you vote to the wrong campaign, just vote again until you're on the correct one (or play and ruin the golds on your splits, your choice.)

**NOTE** for the last two aliases, it will print something in chat every time you press the bind. However, chat has a cooldown, so if you repeatedly hit the key fast, it will look like it's skipping. It's not actually skipping/eating your inputs at all, so beware that you might end up trolling yourself because this.

# How to edit the order of a cycler

In this case, I'll pretend the cycler you want to edit the order of is for main campaigns. Let's say the order goes like this:

```
alias Campaign01 DarkCarnival;	alias Campaign01Say "say Dark Carnival selected"
alias Campaign02 TheParish;		alias Campaign02Say "say The Parish selected"
alias Campaign03 DeadCenter;	alias Campaign03Say "say Dead Center selected"
alias Campaign04 HardRain;		alias Campaign04Say "say Hard Rain selected"
alias Campaign05 SwampFever;	alias Campaign05Say "say Swamp Fever selected"
```

Let's then say you want to make it so that Hard Rain is 5th, and Swamp Fever is 4th instead.

To make Hard Rain 5th and Swamp Fever 4th, simply change the number attached to ``Campaign04`` and ``Campaign04Say`` to ``05``, and vice versa for the one that was originally 05 to 04. It would look like this afterward: 
```
alias Campaign01 DarkCarnival;	alias Campaign01Say "say Dark Carnival selected"
alias Campaign02 TheParish;		alias Campaign02Say "say The Parish selected"
alias Campaign03 DeadCenter;	alias Campaign03Say "say Dead Center selected"
alias Campaign05 HardRain;		alias Campaign05Say "say Hard Rain selected"
alias Campaign04 SwampFever;	alias Campaign04Say "say Swamp Fever selected"
```

Do not touch the other aliases with numbers in the name, they need to stay the same. Make sure to save the file afterward. 

You can move the lines around so the numeric order remains, but it won't make a difference functionality wise. 

If you already have the game open, just write ``exec Cycler`` in the console, replacing ``Cycler`` with the actual name of the file (the console can autofill for you if you press tab/arrow keys), or just exec autoexec again if you put the ``exec Cycler`` line in there.

# Cycler Links

## L4D2 Cyclers

### Main Campaigns

| Order 1       | Order 2       | Order 3       |
|---------------|---------------|---------------|
| Dark Carnival | Swamp Fever   | Dead Center   |
| The Parish    | Dead Center   | Swamp Fever   |
| Dead Center   | Dark Carnival | Dark Carnival |
| Swamp Fever   | Hard Rain     | Hard Rain     |
| Hard Rain     | The Parish    | The Parish    |
| Download      |               |               |

### All Campaigns Legacy

### All Campaigns Newest

## L4D1 Cyclers
