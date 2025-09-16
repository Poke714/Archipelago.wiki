# Pikmin Archipelago (In development)

The Pikmin Archipelago Randomizer currently implements all ship parts as both locations and items, with areas unlocking at 1/5/12/29 parts in the vanilla order. The goal is to collect all 30 ship parts.

The latest apworld will always be available [here](https://github.com/Poke714/Archipelago/releases).

## Requirements

* Install [Dolphin Emulator](https://dolphin-emu.org/download/).
    * Linux users can use the flatpak package [available on Flathub](https://flathub.org/apps/org.DolphinEmu.dolphin-emu).
* A Pikmin ISO - either the European version or the North American revision 1
	* North American revision 0 is currently not supported and will likely lead to undefined behavior.
	* Other regions are currently not supported and will not be recognized be the client.

## Installation

Simply place the downloaded `pikmin.apworld` within the `custom_worlds` folder of your Archipelago installation.

To get an up-to-date YAML template, open the Archipelago launcher after installing the apworld and click `Generate Template Options`.
This creates a template within the `Players/Templates` directory.

## Connecting

1. Open Dolphin and use it to open your unmodified Pikmin ISO. (Make sure `Config > Advanced > Memory Override` is disabled.)
2. Start `ArchipelagoLauncher.exe` (without `.exe` on Linux) and choose `Pikmin Client`, which will open the text client.
    * Once you've opened the ISO in Dolphin, the client should say "Dolphin Status: Connected", followed by the game
    version (GPIP01 for the European version, GPIE01 for the North American version).
3. Connect to the room by entering the server name and port number at the top and pressing `Connect`. For rooms hosted
on the website, this will be `archipelago.gg:<port>`, where `<port>` is the port number. If a game is hosted from the
`ArchipelagoServer.exe` (without `.exe` on Linux), the port number will default to `38281` but may be changed in the
`host.yaml`.
4. You will then be prompted for your slot name. This refers to the `name` entered in your YAML.
5. Start a new save file ingame.

## Known Issues

* Externally receiving a ship part before finishing the tutorial day (by collecting the Main Engine location) will make you unable to to go to sunset. You will have to use a cheat code such as 'Always on day 2' to enable to option to go to sunset in the pause menu. Dolphin should automatically provide such a cheat code in `Tools > Cheats Manager`. You may need to enable cheats in the `Config` menu. You can disable the cheat after the tutorial day. 
* The area select screen only updates after going to sunset. If you unlock a new area while in a menu, you will have to enter any area and go to sunset again.

## Planned Features

- Randomize order of areas
- Add death link (Forcefully ending the day works, no clue how to kill olimar yet)
- Options to maybe make the end of the game less full clear heavy (maybe completion condition can be set to all required or any 25 parts, maybe final trial unlocks earlier and collecting the final trial part counts as a finish, ...)
- Consider filler locations (eg. obtaining a number of pikmin) and filler items (eg. traps that advance the time of day, maybe add pikmin to the onion or some other useful thing)
- Add onion unlocks as locations and items

Feel free to suggest things :)

---

Proper credits and more thorough documentation will eventually be added with the apworld's included game and setup pages.