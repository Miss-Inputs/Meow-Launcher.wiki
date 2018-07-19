Well, perhaps they could be for native games too! Anyway, here's what I got. It's unofficial of course, and I'm pretty sure it won't catch on. But this is what Crappy Game Launcher uses.

# Extensions across all emulated platforms

## X-Platform
What platform is being emulated here: NES, GBA, Arcade, etc. For systems in MAME which aren't arcade games, this shouldn't be "Arcade", and should be "Computer" or "Handheld" or "Cash Counter" or whatever it is instead.

## X-Categories
Games, Applications, etc.

This is basically just based off how TOSEC and Redump organize things. I have some reason for not liking the .desktop specification's "Category" thing that already exists, but I forgot what it was exactly. I'll probably remember if I tried it again.

## X-Filename-Tags
Array separated by colons. Things that go at the end of the filename in brackets, such as `(USA, Europe)`, `(Rev A)`, `(unencrypted)` etc. Normally you would want to remove these from the "Name" field unless you have to not do that, therefore: `Pokemon - LeafGreen Version (USA, Europe) (Rev 1)` becomes display name = `Pokemon - LeafGreen Version` and filename tags = `(USA, Europe);(Rev 1)`

This can be used for disambiguation, so an implementation (I'm just trying to sound fancy actually, just something that reads these .desktop files) can then use this to tell different versions apart, so if there's only one version of Cool Game then it just remains as "Cool Game", but if the user has both "Cool Game (Rev 1)" and "Cool Game (Rev 2)" then "(Rev 1)" and "(Rev 2)" are appended to those names so you can tell them apart.

Basically the end user should not see two desktop files that have the same display name, because then that's confusing, and they can't reasonably know which one is which (unless they view the contents with a text editor, but that's not user friendly).

Not sure if I want to take out the actual brackets at this point, but at the moment I don't.

In the case of a filename not existing or being relevant, this is also used with other things that have things in brackets, for example the full name of a MAME romset.

## X-Extension
Original file extension, should have dot in front and be lowercase. This should _not_ be ".zip" if the file was zipped etc, this should be whatever's inside that zip. If there was no extension (arcade game or perhaps it was inside an emulated filesystem, etc) then this should be left out.

## X-Emulation-Status
Status of emulation (in the emulator that launches this game).

Can be Good, Imperfect, or Broken.

You probably want to get this from some existing compatibility database.

## X-Genre
Self explanatory, but the wording is not self explanatory, because defining consistent wording for genres would be next to impossible, so I'd consider this to just be a free for all.

Note that it's fine for an application (should you choose to launch applications as well as games with this), not just a game, to have a genre. Text Editor is a genre of application, for example. Perhaps "Game Launcher" is Crappy Game Launcher's genre.

## X-Subgenre
Also self explanatory. Well, don't include the genre, that is to say, don't have a genre of "Platform" and then a subgenre of "Platform - 2D" or "2D Platform", the subgenre is just "2D" in that case.

Again, applications can have subgenres too.

Perhaps I should make this an array so you can go as deep into classification as you want? Ehhh... maybe.

## X-NSFW
Boolean; if true, society does not deem this game acceptable for minors. Basically stuff where nudity is a primary focus.

I suppose this is a bit subjective, since varying levels of nudity are differently accepted across cultures. Oh well.

## X-Languages
Languages that this game has, separated by colons if there's more than one. The full name, not the abbreviated language code or anything like that.

Right now, this is the English name of the language instead of that language's native name for itself (e.g. German instead of Deutsch), which I don't really agree with, but it's how languages.ini stores the languages for arcade games so I'd need to do some kind of search and replace there.

## X-Year
Year that this game was released in. Could have ? or x in it if applicable (ideally should be the former to be consistent, because 19?2 or 200? makes sense for a game with an only partially known year, but 2000x doesn't make sense for a game that is _probably_ from 2000 but might not be).

Hmm... maybe I should have X-Month and X-Day. But that information is less accessible.

## X-Author
Company, or perhaps individual, that made the game. Hmm. Not sure if I should consider the developer or publisher to be the author if those are different.

# Mostly pointless extensions that don't really need to be there, unless you like sorting things into lots of folders:
## X-Main-CPU
For arcade games (and other systems emulated by arcade emulators), the primary CPU used in this arcade's game. I suppose for not arcade games, you could put the CPU of the console the game runs on. If you really wanted.

## X-Clock-Speed
Clock speed of main CPU, formatted with SI prefixes and whatnot rather than just being a big number.

## X-Screen-Resolution
Game's video output resolution formatted as "WIDTHxHEIGHT", e.g. "640x480". If it has more than two screens, separate them by " + ", e.g. "320x240 + 640x480". If it's not a raster display and hence resolution is irrelevant, use whatever type the display is instead, e.g. "Vector", or "Vector + 320x240" if you for some reason had both a vector and raster display

## X-Refresh-Rate
Game's video output refresh rate, e.g. "60 Hz". If it has more than two screens, separate them by " + ", e.g. "60Hz + 50Hz".

## X-Aspect-Ratio
Game's aspect ratio formatted as W:H and reduced to the lowest common denomiambmammabllah, e.g. "4:3", "16:9". If it has more than two screens, separate them by " + ", e.g. "4:3 + 4:3".

## X-Number-of-Screens
Should be self explanatory.

## X-Input-Method
Original input method of the game: "Dial", "Paddle", "Light Gun", etc.

"Normal" is preferred over what MAME calls "joy": That is to say, just normal games which just have a directional input and buttons, which therefore maps sensibly to any modern control method for an emulator.

TODO: Rework this to have multiple input methods, if that's relevant.

Maybe I should make this a enum? Just say 'Custom' for weird edge cases? Hmm

First, I need to figure out the difference between what MAME calls "dial" and what it calls "paddle". I must admit, I don't get it.

## X-Save-Type
Method game uses for saving:
- "Nothing" means the game has no save features at all, or some bullshit form of saving like passwords that don't count.
- "Cart" is used to refer to battery, flash memory, or anything that's just inside the cart.
- "Memory Card" refers to a device inserted into a system or controller specifically to save stuff.
- "Floppy" means it saves to a floppy disk, whether that be the original media, or some other disk it comes with.
- "Internal" saves to storage inside the system itself. Most computer games (except really old ones) would count as this.

# For individual platforms
## Arcade (or other platforms emulated as MAME machines)

### X-Source-File
MAME source file (without extension).

### X-Family
MAME parent/clone family: e.g. pacman and puckman are both in the puckman family.

## Mac

### X-Compatibility-Notes
See compat_notes field.

### X-Requires-CD
Boolean, see requires_cd, though it should be self explanatory I guess.

## Atari 7800

### X-Headered
Boolean: ROM has A7800 header. Most emulators seem to require this. Should only really be used internally for command line building and stuff, though.

### X-Invalid-TV-Type
Boolean: ROM is headered, but has invalid TV type byte in header. Also should only really be used internally.

Hmm... maybe I should just add TVSystem.Invalid to TVSystem enum?

## Game Boy

### X-SGB-Enhanced
Game is Super Game Boy enhanced.

### X-Mapper
Mapper name. Should really only be used internally (to detect if a given emulator can launch something or not), but eh, whatever. I'm not your mum.

### X-Nintendo-Logo-Valid
Game contains valid Nintendo logo. Should only really be used internally (to detect if emulator should avoid using a BIOS that'll stop you playing a game with an invalid logo).

## Atari 8-bit

### X-Headered
Boolean: Cartridge has CART header. Should only be used internally.

### X-Cart-Type
Cart type from CART header, currently just numeric.

### X-Slot
For carts: "Left" or "Right" according to which slot it goes in. Should only be used internally.

## Commodore 64

### X-Headered
Boolean: Cartridge has CCS64 header. Should only be used internally.

### X-Cart-Type
Cart type from CCS64 header, currently just numeric.

## Megadrive/Genesis, 32X

### X-Uses-6-Button-Controller
Boolean: Game supports 6 button controller peripheral.

## Atari 2600

### X-Uses-Genesis-Controller
Boolean: Game uses Sega Genesis controller.

### X-Uses-Boostergrip-Controller
Boolean: Game uses Boostergrip controller.

### X-Uses-Kid-Vid
Boolean: Game uses that Kid Vid casette thing.

## DS

### X-DSi-Enhanced
Game is DSi enhanced.

Currently, just saying platform = DSi for DSi-exclusive games... maybe I should make this a tristate thing.

## SNES

### X-Expansion-Chip
Expansion chip used, except with an underscore instead of hyphen due to technical restraints (I should fix that), e.g.: DSP_1, SuperFX, etc

### X-Mapper
LoROM, HiROM, etc

## Various systems

### X-Notes
Whatever isn't covered in the other fields that needs to be said.

### X-Force-Feedback
Game rumbles or something like that.

### X-Product-Code
Product code/serial/whatever you like to call it. Shouldn't be added if it's invalid (or blank due to being homebrew etc).