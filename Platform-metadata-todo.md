Considering the 5 primary food groups of game for recommended dietary intake: roms.py and all associated platforms, mame_machines.py, dos.py and mac.py, scummvm.py

Some of this isn't really possible unless one maintains a separate database, and honestly if my life wasn't in shambles right now I probably would do something like that

And of course the filename doesn't always have the thing

Which I am already doing for DOS/Mac, so they can just have whatever metadata I feel is important enough

- emulation_status
  - All of them except mame_machines
  - Honestly this should be part of emulator_info anyway
- genre (and subgenre)
  - All of roms; ScummVM
- nsfw
  - All of roms and ScummVM; potentially possible with DSi-enhanced DS, Wii, and 3DS
- languages
  - ScummVM, Mac/DOS
- year
  - ScummVM
  - Megadrive/32X with weird copyrights: e.g. Pitfall: The Mayan Adventure, Star Wars Arcade
  - 3DS
  - Atari 2600
  - Wii (also WiiWare, homebrew; latter could be doable)
  - Others, am too tired to list everything
- month, day
  - All without year
  - (having said that, Satellaview could get month/day from header but not year)
  - mame_machines, Mac/DOS
- developer
- publisher
  - Megadrive/32X with weird copyrights: e.g. Pitfall: The Mayan Adventure, Star Wars Arcade
- categories
  - ScummVM, although perhaps I can assume everything is a game? But then some would be what I would call "Trials" or some would also call "Demos" or "Samplers"
- save_type
  - 3DS: Some .cxi files; homebrew
  - Atari 2600 (some homebrews or hacked versions of games might use the SaveKey thing, which would be SaveType.MemoryCard)
  - DS
  - CD-i
  - Engine games (i.e. Doom), should be set to Internal or Nothing depending on the engine
  - DOS/Mac
  - FDS (save to floppy? can I detect that via header?)
  - Game Boy [Color] games with unknown mapper, although perhaps they just shouldn't be there?
  - Master System, Game Gear
  - Game.com
  - Lynx (was Eye of the Beholder the only game ever with saving?)
  - Mega Drive games that break on TMSS and don't have a valid console name (Populous, etc)
  - N64 (Mupen64Plus database might have the requisite info)
  - Neo Geo CD (memory card?)
  - Neo Geo Pocket
  - NES games with UNIF header. NES games with no header at all are like, whaddya gonna do
  - PC Engine, PC Engine CD
  - PlayStation (should be memory card in most cases, but maybe nothing)
  - Pokemon Mini
  - PS2
  - PSP
  - Satellaview (hmm)
  - SNES games with undetectable headers: homebrew and bootlegs mostly, but also HAL's Hole in One Golf and Tengai Makyou Zero so I should see what's going on there (and MACS Basic Rifle Marksmanship)
  - In the cases of Amstrad GX4000, APF-MP1000, Arcadia 2001, Astrocade, Atari 5200, C64GS, Casio PV-1000, Casio PV-2000, Channel F, Coleco Adam, ColecoVision, Entex Adventure Vision, Epoch Game Pocket Computer, Gamate, Intellivision, Mega Duck, SG-1000, Sord M5, Tomy Tutor, Vectrex, Watara Supervision, Speccy; should check if the system itself actually ever supported saving?
  - Atari 8-bit, C64, MSX, MSX2, Sharp X1, Sharp X68000, VIC-10, VIC-20 might save to floppy but might not; and some MSX2 games might save to cartridge
  - Mega CD and Saturn should tell us, but we need a way of handling all kinds of CD image files
  - Virtual Boy
  - GameCube, Wii
- revision
- cpu_info
- screen_info
- input_info

In general, GameCube games compressed to .gcz have a lot of metadata that we can't read at the moment