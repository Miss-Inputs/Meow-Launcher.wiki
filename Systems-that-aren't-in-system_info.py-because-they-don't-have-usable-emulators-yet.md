This is also in system_info.py so I don't know why I have this wiki page here but I'm drunk so oh well

Assuming MAME for all of these unless I know of any other notable emulator which I often don't (I always am looking! I want to get every system in the universe working)  

Remember, this isn't to bash the hard work put in by developers of various emulators that aren't quite there yet or anything like that, it's just that they won't do for my evil purposes purposes. Yet. I like to believe that one day, every single system will be emulated perfectly.


### Because I'm an idiot/lazy (see emulator_info.py comments):
- Doom

## Issues with current emulation last time I checked

### Not gonna work yet (lack of working emulator for Linux):
- 3DO (3do 3do_pal): 4DO doesn't even run well under Wine, under libretro it might work fine but then I'd have to use libretro and I don't wanna; also it's outdated; Phoenix Emu doesn't actually let you launch things from command line (and is non-free and therefore evil)
- Bandai Playdia: Not even a skeleton MAME driver
- Casio Loopy (casloopy): Skeleton driver that has no sound or controls and doesn't really boot anything, BIOS isn't even dumped so that probably doesn't help
- DSi: No emulator yet (and no DS MAME driver), other than No$GBA which isn't available on Linux (and is non-free, so will likely stay that way)
- GameKing (gameking)
- GameKing 3 (gamekin3)
- Konami Picno (picno)
- Leapster (leapster, leapstertv)
- Microvision (microvsn): Yeah the carts count as just normal ROM files, that part's fine; they don't seem to display properly though
- N-Gage: Preliminary emulators, none are playable yet from what I know
- Pippin (pippin): Games won't boot on a Mac either
- Radio 86-RK and variants (radio86/radioram/radiorom/radio16/radio4k): MAME driver exists and boots, doesn't seem to work with actually loading and running tapes
- V.Smile (vsmile): V.Smile Baby (vsmileb) and V.Smile Pro (vsmilpro) don't work either
- Wii U: Decaf might actually work fine, but because it requires OpenGL 4.5, for my purposes it doesn't
- ZAPit GameWave: Not even skeleton driver, and unlikely that anyone would give a damn

### Not gonna work yet (emulation exists but is bad or perhaps that's a bit harsh and I should say "not quite there yet"):
- 1292 APVS / Interton VC 4000 / Voltmace Database / Video Computer H-21 (1292apvs vc4000 database h21): Graphics are corrupted, bleh; NonMAME claims MAME is best
- Atari XEGS (xegs): See rambling in autodetect_a800_region, MAME will only recognize cart type 12 (32KB) which isn't right and in case it wasn't obvious enough how much of a problem this is, some Atari 8-bit carts that are in the XEGS software list won't even run in XEGS; other Atari 8-bit emulators have usability issues
- Dreamcast (dcjp dc dceu): MAME driver doesn't run at full speed here so I didn't get around to seeing if it works with everything (probably does not); Reicast is pretty much the only other option for Linux and isn't usable yet
- FM Towns Marty (fmtmarty): Almost!! MAME has broken graphics for almost everything, no other emulators really known. Could use the FM Towns Not-Marty driver, which does still autoboot CDs, but then I have to potentially deal with the OS and aaaa; NonMAME claims MAME is best for FM Towns Marty (not the computer though)
- GP32 (gp32): No sound, runs at like 20% speed
- Hartung Game Master (gmaster): No sound
- IBM PCjr (ibmpcjr): Joystick support 🅱roke in MAME and PCem too, seemingly. For not carts counts as DOS, although DOSBox-X can emulate PCjr carts (and PC booters) as well, but then it has usability problems (fullscreen) at the moment
- Magnavox Odyssey2, Philips G7400 (odyssey2 g7400): MAME has broken graphics, O2EM is clunky and doesn't really work; NonMAME claims MAME is best
- PC booter: See IBM PCjr; can't just run this on an emulated modern system (e.g. using VirtualBox) as the games would run too fast, so needs PCem or MAME... am I doing something wrong, given stuff has the same joystick problem? Ideally wait for DOSBox to become good
- PC-88 (pc8801): Too many various issues with various games
- RCA Studio 2 (studio2): MAME runs the built in games but no homebrew stuff which is the only interesting usage of the system really; NonMAME claims MAME is best
- Super Acan (supracan): No sound in MAME, doesn't emulate the select button either whatever that does
- Uzebox (uzebox): Runs at 50% speed, which is kind of a shame as it seems kinda cool otherwise

## Issues with me being a fusspot really

### Not gonna work yet (lack of usable emulator):
- Cybiko, Cybiko Extreme (cybikov1/cybikov2, cybikoxt): Quickload slot doesn't actually quickload things, seemingly have to set it up each time; NonMAME claims MAME is best
- Jaguar (jaguar jaguarcd): MAME doesn't work yet; Virtual Jaguar doesn't work with gamepads and has fullscreen issues and hasn't been updated in years and crashed when I tried to run Doom and to hell with any other games; Phoenix Emu doesn't let you launch from the command line
- J2ME (noki3410 noki7110): freej2me doesn't boot all the things yet (I might try it again because I forgot what exactly was wrong with it). All MAME mobile phone drivers are skeletons, though maybe some devices that support J2ME might be usable for this purpose one day
- Mac PPC (pmac6100): SheepShaver requires root access or opening security hole, and also has same issues as Mac 68K (at least it's compatible with everything, except Mac Plus-era stuff and 3D stuff). MAME driver is skeleton. Not sure about QEMU actually, should try that

### Not gonna work yet (usability issues):
- 64DD (n64dd): Almost! See https://github.com/mupen64plus/mupen64plus-ui-console readme, there's just usability issues that mean you need to pass a cartridge with the same features that you want out of the disk and I don't wanna. MAME N64 driver is known for not running at full speed on any reasonable computer
- e-Reader (gba): Almost! VBA-M supports this, but doesn't support loading save files (or even actual dotcode files) from the command line, limiting its use here; nor is there any way to automate the actual scanning from the command line or anything like that so you have to go through menus and select files and that's no fun
- Flash: Available "emulators" have poor compatibility with games; standalone player by Adobe sucks / can't be made fullscreen via command line, can't use gamepads since it's not really meant for that. No modern enough PCs are emulated usably enough to be able to create a Windows/(probably not Linux) install that just runs Flash with a specified game
- Mattel Aquarius (aquarius): Has carts which is nice; MAME doesn't emulate the controllers yet so that's not so nice; NonMAME claims MAME is best
- PC-6001 (pc6001): Uses tapes, although MAME has -cart2 with .cas files which is weird? Can't get them to work, anyway; NonMAME claims MAME is best
- PocketStation (pockstat): Have to keep setting the date/time every time I start the MAME driver and I don't wanna; NonMAME claims MAME is best
- Sega VMU (svmu): MAME is only emulator, makes you set the clock and such every time so it's not saving anything; also apparently it's meant to have sound but doesn't; NonMAME claims MAME is best
- Super Casette Vision (scv/scv_pal): Only supports RAM-enhanced games (e.g. Pole Position II) via software list. If it ever works to my liking, can assume Japanese system (scv) rather than bothering with region detection (because they seem to all be Japanese carts even in Europe, except a Super Soccer cart which is dubious and might just be an alt version and it can piss off because the Japanese cart is in English anyway? Actually, according to TOSEC, all games have English text so that's cool)

## Issues with the system itself being weird

### Tapes being tapes
- Spectravideo 3x8 (svi328/svi328n): Can emulate well via MAME, just that tapes need to be booted manually. There are some demos released as a ROM though. Also I keep forgetting if it's Spectravideo or Spectravision
- ZX Spectrum (spectrum): Can boot tapes manually; other stuff confuses me. Other ZX emulators have magical autoboot stuff, but support for fullscreen and gamepads is poor; NonMAME claims MAME is best. Now you may be thinking: What if you just used +3 disks? Those are nice, you literally just select "loader" with your joystick and it all works fine and dandy. Or snapshots which just load the game instantly. Well that exposes the other issue with the Spectrum and why I hate it: There's no standard joystick, so games might use one or two different types, or worst of all, they might just use none when they really ought to. Not much I can do about that except make a database like I'm doing for DOS and Classic Mac games. Oh also some disks just segfault MAME for whatever reason so I'll have to see what's up with that and whether it's a MAME bug or me doing something wrong
- ZX81: See above

### May work yet but I'm confused:
- Benessee Pocket Challenge v2: Can run this by forcing Mednafen wswan module, but I don't understand the software; no MAME driver though wswan would work there too I suppose
- VTech Creativision (crvision wizzard): Can't seem to start any game whatsoever; NonMAME claims MAME is best

### Am I just a dickhead
- Apple IIgs (apple2gs): Almost works, but too much stuff doesn't work, need to figure out if MAME is the issue or the dumps are. Otherwise, the floppy disks auto-boot, which is nice. There's something in MAME git about fixing a bug so wait until next MAME release (you don't want to upgrade to a git build yourself); NonMAME claims MAME is best
- FM-7 (fm7): Same here with the stuff not working and am I just doing something wrong? Probably
- PC-FX (pcfx): Doesn't seem to actually work in either Mednafen or MAME, am I doing it wrong?

### Decision making hmmmmmm
- ColecoVision Adam (adam): Could do tapes, since they just load automatically (cool!)? Still a lot of waiting though, but yeah, you would in real life too. Also, I don't think I should bother using the Adam for Coleco games, though it seems to make zero difference; NonMAME claims MAME is best
- Quake might be better off as just an individual thing (which doesn't run on toasters) since I don't have mods or mission packs anyway?
- Commodore PET (pet2001 cbm3032 etc): Could make this work - the cbm3032 driver seems to be compatible with everything I've tried so far, and you can use -autoboot_command "run\n" to make it actually autoboot .prg stuff from the -quik slot. The problem is that you also have to put an -autoboot_delay 3 in there to make sure the program can load first before you try to run it which seems really flaky, and also if you try and use -user cb2snd to get sound you get this constant high-pitched noise and fuck that; and what if some programs actually need a different model than CBM 3032? I'd need to figure that out
- Native Linux games: Some work well with fullscreen/gamepad (SuperTux 2, although it feels a bit laggy even on not-toaster); some do not... what's the best way to go about this?

As a general rule, if you find yourself looking at something and being like "Buh? Why are you using MAME/Mednafen/etc for that when SomeOtherEmulator exists?" or "Why not put some system in here because there's SomeOtherEmulator?" it's generally because SomeOtherEmulator sucks at the aforementioned tenets of usability and I don't like that, but anyway there is a good chance I already have tried SomeOtherEmulator  
Also, to hell with RetroArch for various reasons  
In particular, I'll disagree with NonMAME on C64, C128, PET, VIC-20: VICE has kinda weird joystick support, and also... if you have two monitors, it uses Xrandr to disable one of them if you go fullscreen. Fail!!!! Why??? Just leave my video modes alone!!! What's wrong with you?? Also that writeup on NonMAME is clearly outdated  
