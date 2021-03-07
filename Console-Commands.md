# Useful Commands

Commands will be in Bold. Explanations will be after a hyphen (-).

Example: god 1 - stops any survivor from taking damage, god 0 turns it off. 

If you see a number after a command, know you can change that number for different results

You can type the beginning of a command, and use Tab to cycle through the list

[Full list of Cvars](https://developer.valvesoftware.com/wiki/List_of_L4D2_Cvars)

[Tutorial Video from The Master](https://www.youtube.com/watch?v=WdUpaB-3p5U)


# Launch Options

To add these: Right click your game in Steam>Select Properties>General>put these commands in “Launch Options.”

**-lv** - Enables Low Violence. Dead commons disappear instantly, removes blood/mud splatters, and makes explosions kill witches instantly

**-high** - Forces L4D2 to be set as High Priority CPU Usage

**-novid** - Stops the Valve/Game Intro from playing on launch

**-nojoy** - Stops any gamepad that is plugged in from functioning

**-noaafonts** - Removes Anti-Aliasing from fronts

**-console** - Opens the developer console on launch

**-dev** - Prints console information on the upper left corner of your screen (NOT ALLOWED IN RUNS)

**+exec Random_CFG_Here** - Launch the game with whatever .cfg you want (the file must be located in your \cfg folder)

# Console Basics

To bind keys, use: bind “key” “action” - for example, bind c noclip - Now, if you press C, it will turn noclip on. Press it again to turn it off. 

Use quotes for commands with spaces in them, ie: `bind e “kick rochelle”` instead of `bind e kick rochelle`.

Add multiple actions with a semicolon (;), so: `bind c “noclip; give health"` now gives health every time you use noclip.


# Practice 

sv_vote_creation_timer 1 - On versions with a vote timer (any version AFTER 2.0.4.5 except for 2.2.0.3/Newest Single Player) you can use this for practicing. “1” is the number of seconds you have to wait until you vote again. 

god 1 - Stops any survivor from taking damage

kick rochelle; kick coach; kick nick" - to kick (remove from game) any survivor, type “kick” followed by their name. 

z_spawn - spawns a single common wherever your crosshair is pointing

z_spawn; z_spawn; z_spawn; z_spawn; z_spawn; z_spawn; z_spawn; z_spawn; z_spawn - will spawn Nine commons. Increase or decrease the amount of “z_spawns” to choose the horde size

z_spawn Smoker - Spawn any special infected

sv_infinite_ammo 1 - Turns infinite ammo on

director_stop - Turns off the director. No more random hordes (not including scripted hordes), no car alarms, etc. 

changelevel - changes the map you are on without creating a whole new server 

sv_lan - Changes the LAN protocol, should be set to 0 to have friends join your servers

z_difficulty easy - easy, normal, advanced, impossible = easy, normal, hard, expert

Host_timescale 1 - 1 = normal, 0.5 = half, 2 = double, etc

Noclip - Gives you the ability to move wherever you want, in the air, through walls, etc

incrementvar_drawclipbrushes 0 2 1 - will show invisiwalls, two settings. "0 2 1" is min max delta (from incrementvar). So press your bind for this once, get the first setting, press it again for the 2nd setting, 
press a third time to turn off. 

Red = player clips, Purple = stops everything, Blue = Enemy clips

callvote changedifficulty easy - will call a vote to change difficulty Easy/Normal/Advanced/Impossible

callvote changemission C5M1 -  will call a vote to change to Parish

callvote restartgame - will make a vote to restart campaign to first map

give -  to get any item, use tab to cycle through them. (health = 100 health, vomitjar = bile bomb, etc)

upgrade_add - add upgrade to current weapon 

buddha 1 - prevents last person alive from dying (use in case you don't wanna die, but need to take fall damage, stumble, etc)

go_away_from_keyboard - goes idle, only works in co op. bind to a button for speedrun

getpos - get position, console will print out exact coordinate and angle. Copy this

setpos -  paste what you got from "getpos". Will spawn you right on the coordinates you got from getpos

adrenaline_duration 100 - and adrenaline lasts 1:40, use for practice instead of taking multiple

spec_allowroaming 1 - when you die, press space to cycle, and you get a freecam view 

respawn - respawns you

kill - Kills you

kick smoker - "kick (1)smoker” if multiple of that enemy. Replace ‘Smoker’ with any special

sb_add Coach -  Replace Coach with Any survivor (L4D2 survivor l4d1 equivalents: Coach = , Nick = , Rochelle = , Ellis = 

sb_takecontrol Francis -  to take control of them

sb_stop 1 - stops bots shooting/moving

sb_hold_position 1 - stops bots from moving/shooting, but will still teleport

warp_all_survivors_here - will warp all living people to your cursor locations

warp_all_survivors_to_checkpoint - warp to last checkpoint

ai_talk_idle_enabled 0 - will shut up the last survivor

nb_delete_all - removes bots, common, special, tanks, etc

cl_showpos - Shows current XYZ coordinate and Velocity

r_drawothermodels 2 - shows wireframe of objects

bind r "say Text Here" - Use this if you have no mic, if you want to call “Warps” or whatever you want

disconnect - Leaves the server

cl_showhelp 0 - no ingame help messages

z_show_last_area - Shows the line of each player to their last Navmesh

z_debug - Black Magic

z_show_flow_delta - Black magic

director_must_create_all_scavenge_items 1 - Forces director to use all spawn locations

director_debug_scavenge_items - Spawns each item

director_override - Forces each item to spawn?

inferno_flame_lifetime 0 - Sets fires from Molly’s to disappear after 0 seconds

# Splitscreen 

ss_map c5m1 - Opens a map in Splitscreen Mode

connect_splitscreen localhost 2 - Loads in your second player

bindtoggle "key" in_forceuser - to switch between players (needs sv_cheats 1)

ss_splitmode 0 - (0 = vertical; 1 horizontal)

For Boosting:

alias +cmd2attack "cmd2 +attack"

alias -cmd2attack "cmd2 -attack"

bind “key” +cmd2attack - Allows you to Shoot the GL as the second player


# Mouse Settings

m_rawinput 1 - turns Raw Mouse Input On (not available on older versions, use rInput if you want)

sensitivity 0.25 - Change “0.25” to whatever you want

***There is also m_customaccel, m_customaccel_exponent, m_customaccel_max, m_customaccel_scale, m_mouseaccel1, m_mouseaccel2, m_mousespeed, m_filter, m_pitch, and m_yaw. But these are rarely used by anyone***

# Crosshair Settings

cl_crosshair_dynamic 0 - Makes the crosshair static, 1 makes it move

cl_crosshair_red - To edit the color. For white, use 255

Cl_crosshair_green  - 

cl_crosshair_blue - 

cl_colorblind - Gives crosshair black outline

cl_crosshair_alpha 255 - Makes Crosshair Opaque, 0 to make it transparent

cl_crosshair_thickness 1 - Makes Crosshair Small

# Network Settings

rate 10000 - Default is 10,000. Max is 30,000. You can change this value to try to sync your load times with your Co-op partners

cl_cmdrate - Number of Command Packets per Second to send


cl_interp 0.33 - Default 1. Use this to make hitboxes more accurately match their models

cl_interp_ratio - Black Magic

# Audio Settings

snd_mixahead 0.05 - Essentially lerp but for your Audio

closecaption 1 - Turns captions on

cc_predisplay_time 0 - Makes the CC box not appear early

cc_linger_time 0.5 - Makes the CC box disappear faster

snd_musicvolume "1.00" - Volume specifically for music

volume - You can bind multiple volume levels to multiple keys, so you can turn the game up or down with just a button press.

# Video Settings

**Note, these are not usual cvar’s. Putting them into console, autoexec, or config will do nothing. You must put these in \left4dead2\cfg\video.txt**


setting.cpu_level - Effect Detail (0 = Low, 1 = Medium, 2 = High)

gpu_level  - Shader Detail (0 = Low, 1 = Medium, 2 = High, 3 = Very High)

mat_antialias - Anti-Aliasing (0 = None, 2 = 2x, 4 = 4x, 8 = 8x)

mat_aaquality - 

mat_forceaniso - Filtering Mode (2 = 2x, 4 = 4x, 8 = 8x, 16 = 16x)

mat_vsync - Vsync (0 = Off, 1 = On)

mat_triplebuffered - Triple Buffered Vsync (0 = off, 1 = on)

mat_grain_scale_override - Film Grain Amount (0 = None

mat_monitorgamma - Monitor Gamma Levels 

gpu_mem_level - Texture Detail (0 = Low, 1 = Medium, 2 = High)

mem_level - Paged Pool Memory (0 = Low, 1 = Medium, 2 = High)

mat_queue_mode - Multicore Rendering (-1 = On, 0 = Off)

defaultres - Resolution Width

defaultresheight - Resolution Height

aspectratiomode - Aspect Ratio (0 = 4:3, 1 = 16:9, 2 = 16:10)

fullscreen - Fullscreen mode (0 = Off, 1 = On)

nowindowborder - Windowed Borderless (0 = Bordered, 1 = Borderless)

If you experience Multicore Rendering, Vsync, or other Video Settings reverting every time you launch the game, you can set your video.txt to read only. Keep in mind, low Effect settings are good for seeing through some objects (like the fence in Swamp Finale) but if you have it set to low, the game will sometimes turn your Multicore Rendering off. 

# Extra
cl_viewmodelfovsurvivor 51 - Default is 51. Use this command to change your survivors arms. You can even make it so when you switch to a certain item slot, your FOV changes with it. Example: “bind 4 “slot4; 

cl_viewmodelfovsurvivor 100”

r_cleardecals - Removes blood splatter, bullet holes, and explosion marks. Can bind to your reload (or any) key, so everytime you reload, it clears all decals.
