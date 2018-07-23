In order to be considered for this project, an emulator must do the following things:

1. Can go fullscreen, and will not change my desktop resolution, and will behave itself when I have more than one monitor: does not blank out or disable the monitor that it is not displayed on, does not try and display across multiple monitors unless specifically requested to (and makes sensible use of such a feature), does not display in the middle of two screens.
2. Can map any reasonable controls to any gamepad supported normally by the host OS. Basically, keyboards should only need to be used for entering text (it would not be "reasonable" to want to map all keyboard keys to gamepad buttons, because you can't really do that); and mice should only be needed for pointing at things (such as light guns, or for some genres actually emulating a mouse) (or as an analog input device that emulated analog controllers can be mapped to; e.g. it is reasonable to map a paddle control to moving the mouse left and right). If a system had an inbuilt joystick interface, it should emulate that joystick properly.
3. Can launch a specified ROM from the command line, without accessing further menus or GUI elements. This is sort of a given for being used in Crappy Game Launcher, and would defeat the purpose if you just had to open stuff from the menu anyway. But I feel like that should also include having to do some kind of "start game" menu item, and not just having to select a game from a menu.
4. Can put ROMs anywhere you like, even on a network drive. Doesn't count if the emulator just copies them into some other directory.
5. Can name ROMs anything you want (in accordance with the filesystem's restrictions).
6. Can store save files anywhere you like, where the emulated system has save files. At the very least, can choose the directory to store those save files into, and the emulator can organize the contents of that folder how it wants.
7. Must do all these things on Linux, because that's what system I use, and what Crappy Game Launcher targets. On 64-bit as well.

Probably forgetting some others.

If there is a reasonable workaround to make an emulator that does not meet all these work as though it does, then it should be used.

5 isn't necessarily applicable to everything, I suppose.

Note that this isn't to bash the hard work put in by developers of emulators that don't meet these requirements or anything like that, it's just that they won't do for this project's purposes. Yet.

It is the mission of this project to apply these "commandments" to every system imaginable, by any means necessary.