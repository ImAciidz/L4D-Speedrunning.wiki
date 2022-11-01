## Submission/Proof Requirements
* **ALL RUNS require proof in the form of demo files AND suitable video (with game audio)**. Proof must remain publicly available for at least 6 months in order for runs to remain on the leaderboard - ideally you will keep it up permanently.

*  **VIDEO PROOF:** Video must be recorded as you play (not demo playback) and be uncut for the duration of run time. The submission video must contain mostly the speedrun itself (some extra footage is fine, but a whole livestream/session of attempts is not). Game audio must be clear enough to confirm that no addons or modifications were used. **Video must be hosted on a permanent platform, such as YouTube or as a Twitch highlight**. A Twitch VOD is not acceptable as it will expire.

* **DEMO PROOF: As of January 1 2022, ALL PC RUNS must have demo proof in addition to video.** For co-op, all players in the run must record and link their zipped demos in the submission. It is highly advised that you install [SST](https://mikes.software/sst/) which adds some functions to make demo recording easier (and is required for certain categories). **Demo recording must begin BEFORE you take control on the first level of the run, and demos must be recording at all times you are loaded into a level for the entire duration of the run. If you need to go to the main menu or run the `map` command at any point during a multi-campaign run, you need SST in order for the run to be valid.** Click [HERE](https://github.com/ImAciidz/L4D-Speedrunning/wiki/Demos) for a guide on recording demos, and an explanation of the extra features that SST offers for demo recording.

* **ALL ADDONS AND MODIFICATIONS TO THE GAME OF ANY KIND** (outside of config/autoexec) **ARE BANNED FROM USE.** This includes **ANY** kind of textures, reskins, changes to audio, **autojump (autobhop) scripts**, null movement/null cancelling scripts, macros, etc. Custom crosshairs are allowed as long as they are done externally (RTSS, HudSight, mike's xhair program, etc.)

* **AS OF NOVEMBER XX 2022, KEYBINDS AND ALLOWED COMMANDS follow specific rules which you can find at the bottom of this rules page.**

* **All co-op runs must be played on a local server** (via lobby or `map` command), and the submitted perspective must be of the host, or whoever loads first. Co-op runs can be completed with any number of 2, 3 or 4 players. Only players who were present at the start of the run and completed at least one whole campaign can be credited in the record.

* You must keep the red "4" loading icon in the top right unobstructed during loading screens, and should capture the mouse cursor for accurate load removal.

* It is highly recommended for any runners on PC to use LiveSplit and the included autosplitter. It can be enabled by right-clicking in Livesplit, clicking “Edit Splits”, and clicking “Activate”, however it is not required for your run to be verified.

* Milliseconds (ms) are used only as a tiebreaker by verifiers, please leave it blank when submitting.

## Gameplay Requirements

* For runs that have multiple campaigns, they can be played in any order you'd like, but each campaign must be played in a single, unbroken instance, from its first map to its last. 

* In order for a campaign to be considered completed, all HUD elements must disappear upon entering the escape vehicle in a finale. An incomplete campaign will invalidate a run.

* You cannot change game versions mid-run, you must commit to what you started with.

* Playing on Realism is allowed.

## Timing

* Run time starts when any element of your HUD appears in the first map.

* Ends on the last frame any element of your HUD can be seen during the escape in the final map.

* For runs starting on No Mercy, time starts when you enter first-person view.

* It is not required to show a timer for a valid submission, unobstructed gameplay is all you need.

* A tutorial on how to calculate a without loads time manually is available in the "Guides" section.

## Keybinds/Commands

**These commands may be bound to any number of keys, but must be bound directly, not as part of an alias or with other commands on the same key:**
* `+forward`
* `+back`
* `+moveleft`
* `+moveright`
* `+jump`
* `+duck`
* `+speed`
* `+attack`
* `+attack2`
* `+zoom`
* `+use`
* `+reload`
* `+voicerecord`
* `+mouse_menu QA`
* `+mouse_menu Orders`
* `+showscores`
* `impulse 100` (flashlight)
* `impulse 201` (spray)
* `slot{1-10}`
* `lastinv`
* `invprev`
* `invnext`
* `go_away_from_keyboard`
* `chooseteam`
* `toggle_duck`
* `cl_fullupdate` - **SEE BELOW**

**These commands can be used, and may be bound to keys and combined in aliases, including key-toggling and cycling scripts:**
* `bind`
* `Vote [Yes/No]`
* `callvote`
* `messagemode`
* `messagemode2`
* `say`
* `say_team`
* `motd`
* `map <map name> <difficulty> <mode>`
* `rate`
* `jpeg`
* `screenshot`
* `setinfo name <name>`

**These cvars can be modified, and may be bound to keys and combined in aliases, including key-toggling and cycling scripts:**
* `volume`
* `snd_musicvolume`
* `cl_viewmodelfovsurvivor` (on game versions that support it)
* `fov_desired` (on game versions that support it)
* `cl_showpos`
* `cl_showfps`
* `cl_colorblind`
* `cl_glow_*`
* `cl_crosshair_*`
* `cl_interp`
* `cl_interp_ratio`
* `cl_cmdrate`
* `cl_updaterate`
* `net_graph`
* `fps_max`
* `sensitivity`
* `snd_mixahead`
* `snd_STUFFTOBEFOUND`
* `m_ commands`
* `cc_predisplay_time`
* `cc_linger_time`
* `cc_anything_else_we_forgot_kappa`
* `closecaption`
* `demo_*`
* `name`
* `engine_no_focus_sleep`
* `con_fiter*`

**A note on cl_fullupdate:**
* There currently exists a bug in the game (only confirmed to exist on the newest patch as of November 2022, and possibly 2.2.0.3) where FPS will suddenly drop drastically, sounds will stop playing, and the game will eventually crash given enough time. This was previously bypassed/fixed by recording a demo (which triggers a "full update"), but now that demo recording is required to be uninterrupted for the entire duration of the run, this "fix" is no longer usable. As a result, we have removed cheat protection from cl_fullupdate in SST v0.5. **You are ONLY permitted to use the command if you are experiencing this bug; people found to be using the command for any other reason, whether it be intentional, accidental, or otherwise - are subject to having their run get rejected at the discretion of the mod team.** An example of this bug can be found HERE (link a video or clip ideally).

**All other commands should be assumed to be *banned*. For the avoidance of doubt, using these commands, or changing them from default/game-controlled values is sure to get your run rejected:**
* `sv_cheats`, or any command/variable/game state requiring `sv_cheats`
* `developer`
* `z_difficulty`
* `kick`
* `kill`
* `wait`
* `thirdpersonshoulder`
* `changelevel`
* `jointeam`
* `mp_*`
* `sv_*`
* `director_*`
* `z_*`
* `sb_*`
* `nb_*`
* `nav_*`
* `script*`

**This banned list is not exhaustive, only the *whitelisted* commands above are allowed.**

**If you feel something is missing from the whitelist, or wish to seek clarification, please contact a moderator through the Discord server.**

**Attempts to abuse any potential loopholes in this white/blacklist (or the rest of the rules in general) will be dealt with at the discretion of the mod team.**

[RULES CHANGELOG](https://www.speedrun.com/l4d2/thread/acuoh) 