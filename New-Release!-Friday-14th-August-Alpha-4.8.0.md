# Alpha 4.8.0 Final Build - August 14 2020 "Chocolate Keyboards and Frikandel"
## Next Major Update (5.0.0 Anniversary Edition) December 2020

## MAJOR INPUT UPDATE!

* > ❕✅🐲 New Selectable Input system
* > ❕✅🐲 Added new legacy Input to fix regressions in Windows and Ubuntu
* > ❕✅🐲 Fixed bug with Modern XInput method causing slowdowns
* > ❕✅🐲 Fixed bug with ParaPara Controller not being detected
* > ❕✅🐲 Fixed bug with Bemani Controllers not being detected
* > ❕✅🐲 Fixed bug with Hori PS2 Controllers not being detected
* > ❕✅🐲 Fixed bug with PS2 Adapted Controllers not being detected
* > ❕✅🐲 Added new Init() functions for controllers
* > ❕✅🐲 Added new ReAssign functions for controllers
* > ❕✅🐲 Fixed error in update loop that added controllers twice to the system
* > ❕✅🐲 Fixed edge case crashes when adding names to controllers plugged in
* > ❕✅🐲 Fixed error in option row not setting the preference value.
* > ❕✅🐲 Added new ``UseOldJoystickMapping`` preference to choose your input system
* > ❕✅🐲 Fixed some older controllers causing a stuck button
* > ❕✅🐲 Fixed some older controllers (Pre-2009) from polling at 250ms

This edition features another rewrite of the Input System for OutFox. Due to windows updates, (and Ubuntu updates) that have directly affected several of our users, we have taken the time to bring forward our plans to fix this sooner rather that later.

What this means to you, our players. You now have a choice of using the XInput which will be enabled by default, (and has been the norm since alpha 4.5) which gives the familiar buttons on the XBox controller. We have added a new controller option row in the 'Experimental Settings' which will allow easy change, you will need to reboot your game to reinitialise the input system, but we will make this a non-game reset option in a future update. There is also a preference you can edit which is called ``UseOldJoystickMapping`` setting this to ``0`` sets the XInput mode, and setting this to ``1`` enables the legacy mode for your controller of pad. You will likely need to check your offset for this update, if you are swapping modes, as some controllers behave slightly different in legacy/XInput. If you have an SMX pad, you can use either mode, but some players have mentioned that legacy 'feels tighter' than XInput for this pad. Give it a try and let us know your thoughts.

This new mode allows for more than 4 controllers (which XInput is limited to by design), and does not require a mapping for the ``gamecontrollerdb.txt`` file which XInput pads require. This new mode allows the older Joystick path to run, which is based on HIDAPI, thus giving us a greater level of controller support than ever before. If your controller does not show up in OutFox, or has become troublesome since the operating system updates, this is the mode for you. If you have any issues with the new system (bear in mind, you WILL need to go to Key mapping and map all the buttons for your controller to their actions. YOU DO NOT NEED TO USE CONTROLLER MAPPING WITH THIS MODE!

The legacy mode returns to a slightly more familiar system from 5.1/5.0 so those of you with particularly troublesome controllers will no longer have issues. The ParaParaParadise Controller prefers to be on legacy. So if you use OutFox for Para/ParaStar/EKS-D remember to set this in your game, and restart. The PPP Controller needs to be plugged in BEFORE you start the game, due to how windows operates now. This is true for Ubuntu also. Mac OSX now also properly supports this controller.

On the subject of ParaPara Paradise, this month has seen a lot of work and collaboration to finally fix some of the glaring issues for this mode. We will continue to do this for all our modes, so look out for updates!

## ParaPara Paradise mode has been given a swathe of fixes:
* > ❕✅ Fixed Noteskin loading on PPP mode
* > ❕✅ Fixed missing theme elements on PPP mode
* > ❕✅ Added new timing windows for PPP mode, which match the PS2/2nd Mix games
* > ❕✅ Added new judgement names for PPP mode to match PS2/2nd Mix
* > ❕✅ Added new Tick hit support - This allows for a hit if the sensor is triggered, as per the original games
* > ❕✅ Added new Hold Tick Hit support - Fixes a long overdue bug in holds on PPP mode.
* > ❕✅ Added new column style 'active' when a sensor is triggered, to closer match the original games
* > ❕✅ Added 2 player support for PPP mode
* > ❕✅ Fixed PPP controller buttons not being recognised in game
* > ❕✅ Added new default noteskin for PPP mode
* > ❕✅ Added new Jara noteskin for PPP mode
* > ❕✅ Fixed evaluation screen elements causing an edge case crash
* > ❕✅ Fixed how the game records play details to be more accurate to the original play experience.
* > ❕✅ Fixed Rate mode being set to a weird value
* > ❕✅ Fixed Speed Mod. For accurate arcade experience, use A or C mod, between 100-300, we feel the sweet spot is 125-175
* > ❕✅ Fixed missing gameplay elements

We hope you all enjoy the new revamped Para Mode, and remember it's also playable on MacOS fully for the first time! If you have any feedback or questions please do not hesitate to contact us on the discord!

## New Loading Window
* > ❕✅🐲 New loading song error checking - The log will tell you about bad songs
* > ❕✅🐲 New loading window system
* > ❕✅🐲 Support UTF-8 on new loading window
* > ❕✅🐲 New themeable loading window
* > ❕✅🐲 Custom Font loading support
* > ❕✅🐲 New font rendering

This version sees the launch of a new loading window, which has plagued the game since 2007. We plan to use this new window for more features in the future, and it will become fully themeable for those of you that wish to modify it. It is cross platform so replaces the legacy Linux Loader, and the horribly bugged MacOSX loader. The other good thing about this mode is when you load songs, it will check your audio files for availability. What this means, if the file is corrupted or damaged, or just unable to be loaded by the game, you will get a notice in your log file. For ease of viewing, you can scan the games songs with the new version, then check out ``info.txt`` in your ``/logs`` folder. if you have any damaged songs or corrupt mp3s etc, they will be logged here. An example from my own simfile collection:

``WARNING: Sound file /AdditionalSongs/parapara/Big O/Big O.ogg couldn't be opened: . Please check it is not corrupted and redownload the file.``

We hope you find this a welcome addition, as it will prevent some sudden crashing or silence being played in the song wheel. This feature will be worked on in the future, so if you have any ideas please throw them our way!

We have plans to allow the online patcher and for configurations to be changed/set up for the future, so I'm hoping it is stable for you all and works as designed.

## New MP3 Driver:
* > ❕✅ Removed libMAD and it's dependencies
* > ❕✅ Added new dr_mp3 MP3 Driver (clean for closed source phase)
* > ❕✅ Added new libmpeg123 MP3 Driver (not in repo but available for open source phase)
* > ❕✅🐲 Fixed internal Threads overflow
* > ❕✅🐲 Fixed internal buffer sizes
* > ❕✅🐲 Set modern system settings to allow transition

This has been in the background for some time. LibMAD has been a bit of a thorn in our side for some years, and as it is also GPL, it does not really fit with our closed source phase, so we have spent the past 3 months working on a resolution. We have two drivers, Libmpeg123, and dr_mp3. Libmpeg123 will be added when we open source, and currently is on a closed branch not for distribution. dr_mp3 is the new library we have chosen to fully support as it finally adds VBR support, it's lightweight, and also finally stops one of the ``broken_pipe`` problems on the Raspberry Pi 2/3 boards. It also has meant we have taken the time to identify more problems with the sound delivery in the game, so we will be fixing these in the future. For now we have tweaked the pipe to be consistent across drivers, so this also has given us a better experience across the different modes. We also will be looking at a new asynchronous loading mode for Keysounds, primarily for beat/popn so the load times will be reduced and this will deliver a better player experience.

If you experience any issues with the new sound driver, do let us know, but it has had some serious testing so we're hoping it is stable and sane for you guys!

The other fixes for this month include:

**ALL:**
* > ❕✅🐲 Fix texture buffer inconsistencies in RageTextureManager
* > ❕✅🐲 Fixed resolution of some broken actorframe calls
* > ❕✅ Fixed several pointer dereferences in actor handling
* > ❕✅ Fixed a few missing casts in the GL pipe
* > ❕✅ Fixed missing oem102 key for foreign keyboards
* > ❕✅ Fixed bad issues with variables in RageSurface
* > ❕✅ Revert C++ opts until the new compile method is finished
* > ❕✅ Fixed absf math issues when calculating locations
* > ❕✅ Fix compiler unoptimised functions causing slowdown on tweens
* > ❕✅ Prevent centering when > 1p occurs
* > ❕✅ Fix sizing on > 6/8 panel modes
* > ❕✅ Fix size of notefild via AR over ScreenWidth
* > ❕✅ Allow HoldJudgements to receive Player variables
* > ❕✅ Change round method on stats display
* > ❕✅ Support for toggling audio preview modes for ScreenSelectMusic
* > ❕✅ Fix some analogue inputs being seen as 'depressed' when they were not (Thanks JapanYoshi)
* > ❕✅ Fix left analogue sticks not being detected on some controllers (Thanks JapanYoshi)
* > ❕✅🐲 Changed the use of ragefile within sound engine
* > ❕✅🐲 Removed GL 4.6 and 3.3 due to windows 10 update bugs killing the intel driver
* > ❕✅📝 Fixed Esc not leaving test input screen [Issue #41](https://github.com/TeamRizu/OutFox/issues/41) (Thanks Moru!)
* > ❕✅📝 Allowed early dismissal of input keybind warning [Issue 40](https://github.com/TeamRizu/OutFox/issues/40) 
* > ❕✅📝 Fixed non-random Seed generation for game/stage [Issue 38](https://github.com/TeamRizu/OutFox/issues/38) (Thanks JustinLove)
* > ❕✅📝 Fixed Game Crash in Extended/Course Mode [Issue 29](https://github.com/TeamRizu/OutFox/issues/29) (Thanks Jubo)
* > ❕✅📝 Fixed FPS Slowdown on some GPUs [Issue 25](https://github.com/TeamRizu/OutFox/issues/25) (Thanks LightningSkunk)
* > ❕✅📝 Fixed Notefield Overlaps on Center 1 player [Issue 24](https://github.com/TeamRizu/OutFox/issues/24) (Thanks SilentTempest83/Neko²)
* > ❕✅📝 Fixed Random noteskins failing to activate [Issue 21](https://github.com/TeamRizu/OutFox/issues/21) (Thanks bibusdax)
* > ❕✅📝 Make ScreenTextEntry handle caps lock once more [Issue #13](https://github.com/TeamRizu/OutFox/issues/13)(Thanks Moru!)

**Windows:**
* > ❕✅ Fixed dll issues with older videos
* > ❕✅ Fixed edge case overflow on ttf loading
* > ❕✅ Fixed missing return path
* > ❕✅🐲 Removed Loading Window win32 and its baggage
* > ❕✅🐲 Removed deprecated WINAPI callbacks

**Linux:**
* > ❕✅ Fixed missing EGL calls in compile
* > ❕✅🐲 Re-add MacOSX 10.16 optimised code as it offers better stability
* > ❕✅🐲 Removed Loading Window linux and its baggage
* > ❕✅🐲 Removed deprecated GTK dependencies
* > ❕✅🐲 Removed deprecated X11/XRandR dependencies
* > ❕✅📝 Added upstream fix to use GLVND [SM Issue 1860](https://github.com/stepmania/stepmania/pull/1860) (Thanks mwkroening)

**MacOSX:**
* > ❕✅ Fix discord linking for status updates
* > ❕✅🐲 Removed Loading Window and its baggage
* > ❕✅🐲 Removed Darwin era dependencies
* > ❕✅ Fix CMake folder inclusion

**ARM/ARM64: (Raspberry Pi etc)**
* > ❕✅ Fix char overflow
* > ❕✅ Fix legacy 32bit FFMPEG builds
* > ❕✅ Adjust Sound buffer sizes to ease CPU load

**Community Content:**
* > ✅ Translations updated from Moru, SHRMP0 and SheepyChris  (Brazilian Portuguese)
* > ✅ Translations updated from MoNeko (Polish) 
* > ✅ Translations updated from Hanubeki (Japanese)
* > ✅ Translations updated from Jose_Varela (Spanish)