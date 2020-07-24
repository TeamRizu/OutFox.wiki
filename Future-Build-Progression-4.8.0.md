## **Alpha Build 4.8.0 - 14th August "Chocolate Keyboards and Frikandel"**

**ALL:**
* ❕✅🐲 New loading song error checking - The log will tell you about bad songs
* ❕✅🐲 New loading window system
* ❕✅🐲 Support UTF-8 on new loading window
* ❕✅🐲 New themeable loading window
* ❕✅🐲 Custom Font loading support
* ❕✅🐲 New font rendering
* ❕✅🐲 Fix texture buffer inconsistencies in RageTextureManager
* ❕✅ Fixed missing oem102 key for foreign keyboards
* ❕✅ Fixed bad issues with variables in RageSurface
* ❕✅ Revert C++ opts until the new compile method is finished
* ❕✅ Fixed absf math issues when calculating locations
* ❕✅ 2 New Mp3 Drivers to remove licencing issues (One used while we're in closed alpha)
* ❕✅ Fix compiler unoptimised functions causing slowdown on tweens
* ❕✅ Prevent centering when > 1p occurs
* ❕✅ Fix sizing on > 6/8 panel modes
* ❕✅ Make ScreenTextEntry handle caps lock once more
* ❕✅ Fix size of notefild via AR over ScreenWidth
* ❕✅ Allow HoldJudgements to receive Player variables
* ❕✅ Change round method on stats display
* ❕✅ Initial hold judgement customisation support
* ❕✅ Fix some analogue inputs being seen as 'depressed' when they were not (Thanks JapanYoshi)
* ❕✅ Fix Left Analogue sticks not being detected on some controllers (Thanks JapanYoshi)
* ❕✅🐲 Changed the use of ragefile within sound engine
* ❕✅🐲 Removed GL 4.6 and 3.3 due to windows 10 update bugs killing the intel driver
* ❕✅📝 Fixed Esc not leaving test input screen [Issue #41](https://github.com/TeamRizu/OutFox/issues/41) (Thanks Moru!)
* ❕✅📝 Allowed early dismissal of input keybind warning [Issue 40](https://github.com/TeamRizu/OutFox/issues/40) 
* ❕✅📝 Fixed non-random Seed generation for game/stage [Issue 38](https://github.com/TeamRizu/OutFox/issues/38) (Thanks JustinLove)
* ❕✅📝 Fixed Game Crash in Extended/Course Mode [Issue 29](https://github.com/TeamRizu/OutFox/issues/29) (Thanks Jubo)
* ❕✅📝 Fixed FPS Slowdown on some GPUs [Issue 25](https://github.com/TeamRizu/OutFox/issues/25) (Thanks LightningSkunk)
* ❕✅📝 Fixed Notefield Overlaps on Center 1 player [Issue 24](https://github.com/TeamRizu/OutFox/issues/24) (Thanks SilentTempest83/Neko²)
* ❕✅📝 Fixed Random noteskins failing to activate [Issue 21](https://github.com/TeamRizu/OutFox/issues/21) (Thanks bibusdax)

**Windows:**
* ❕✅ Fixed dll issues with older videos
* ❕✅ Fixed edge case overflow on ttf loading
* ❕✅🐲 Removed Loading Window win32 and its baggage
* ❕✅🐲 Removed deprecated WINAPI callbacks

**Linux:**
* ❕✅ Fixed missing EGL calls in compile
* ❕✅🐲 Re-add MacOSX 10.16 optimised code as it offers better stability
* ❕✅🐲 Removed Loading Window linux and its baggage
* ❕✅🐲 Removed deprecated GTK dependencies
* ❕✅🐲 Removed deprecated X11/XRandR dependencies
* ❕✅📝 Added upstream fix to use GLVND [SM Issue 1860](https://github.com/stepmania/stepmania/pull/1860) (Thanks mwkroening)

**MacOSX:**
* ❕✅ Fix discord linking for status updates
* ❕✅🐲 Removed Loading Window and its baggage
* ❕✅🐲 Removed Darwin era dependencies
* ❕✅ Fix CMake folder inclusion

**ARM/ARM64: (Raspberry Pi etc)**
* ❕✅ Fix char overflow
* ❕✅ Fix legacy 32bit FFMPEG builds
* ❕✅ Adjust Sound buffer sizes to ease CPU load

**Community Content:**
* ✅ Translations updated from Moru, SHRIMP0 and SheepyChris  (Brazilian Portuguese)
* ✅ Translations updated from MoNeko (Polish) 
* ✅ Translations updated from Hanubeki (Japanese)
* ✅ Translations updated from Jose_Varela (Spanish)

(24/07/20)