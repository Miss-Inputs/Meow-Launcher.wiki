Aka why I put this emulator in emulator_info and not that other one

Life goal: Learn every programming language enough to fix all the issues with all the emulators, whether by pull request or inventing some weird workaround; eventually achieve world peace as every single emulator is added to emulator_info

All things are for 64-bit Linux, so if an emulator is available for that platform but it only does these things on Windows, no dice

Necessary for the thing to even work with a launcher of any kind:
- Can launch a specified ROM from the command line, without accessing further menus or GUI elements (i.e. no having to go to "Open ROM")
- Can put ROMs anywhere reasonable, even on a network drive; probably doesn't count if the emulator copies them elsewhere because that'll just use up a lot of space potentially; and named anything reasonable

Necessary to provide a seamless gaming experience (a requirement for this project because that's the goal, but not necessarily for any other game launcher):
- Can go fullscreen without changing resolutions
  - Does not blank out or disable the monitor that it is not displayed on
  - Basically does not touch my damn existing display settings at all
  - Does not display in the middle of two monitors
  - If I sound crabby I guess I am
- Can map any controls to any gamepad supported normally by the host OS
  - i.e. in the case of Linux, doesn't matter if it's an Xbox 360 controller or it's some random unknown USB HID controller
  - Within reason, keyboards for emulated computers can still use the keyboard, and things like mice and lightguns can use the mouse; but if a computer has a joystick as well as a keyboard that joystick should be mappable to a gamepad

Necessary so that things remain seamless even if different emulators are used and mixed and matched:
- If emulated system has save files; can put them in any directory rather than just a pre-defined folder in the user's home directory, or next to the ROM
  - Hopefully uses same file extension as other emulators do, or can change the filename pattern (people please just use .sav if it's a raw dump of battery backup etc)
  - Hopefully doesn't store things into subfolders of that folder or other weird organizational schemes, unless it's inherent to how the emulated system works and/or all the emulators do that
  - Can be a bit tolerant of this if there's only one emulator anyway, but being able to put them on a network drive is always good when you have multiple computers; so hopefully
  - This doesn't completely apply to savestates since by nature they are going to be incompatible across different emulators, but being able to use them across different devices running the same emulator is a nice to have and always appreciated

Nice to have but it bugs me if it's not a thing
- Can put BIOS files (if applicable) in any given location
- Can name BIOS files whatever

Real bummer that RetroArch (or some other libretro thing that I know of) doesn't tick all these boxes, because if it did, it would enable to tick all sorts of boxes for other emulators that otherwise wouldn't

Anyway I don't really want to pick on specific emulators that don't tick all these boxes, or at least not in public, because then it looks like I'm having a go at the authors that just do this stuff in their free time