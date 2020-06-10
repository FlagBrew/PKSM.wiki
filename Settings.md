In Settings you can modify certain behaviors of PKSM. Each tab has it's own settings.

> This screen can only navigated with the touch screen, except to exit which can be done by pressing `B`.

### Tab 1: Language

<p align="center"><img src="./screenshots/settings-language.png" /></p>

This screen is used to set the language of PKSM.

To change the language tap the box next to the language you wish to use.

### Tab 2: PKSM Defaults

On this screen, you are able to configure the default settings for some fields when you generate new Pokemon.

<p align="center"><img src="./screenshots/settings-defaults.png" /></p>

The fields can you set are the following:
- TID (Trainer ID)
- SID (Secret ID)
- OT (Original Trainer)
- 3DS Region
- Country
- Subregion (State, province, or other subdivision of a country)
- Day (caught/hatched day)
- Month (caught/hatched month)
- Year (caught/hatched year)

> Tip: Setting any of the date defaults (Day, Month, Year) to 0 will make PKSM use that portion of the system's current date.

### Tab 3: Miscellaneous Settings

On this screen, you're able to change miscellaneous functions.

<p align="center"><img src="./screenshots/settings-misc.png" /></p>

- Automatically backup on load:
    - This will back up your game's save file when you first load it into PKSM.
    - This will also back up PKSM's bank storage when you load the bank.
    - This setting is turned **on** by default.
- Edit during transfers:
    - When transferring Pokemon from your bank to your game, PKSM will edit it to make sure that the Pokemon's information is compatible with the game.
    - This setting is turned **on** by default.
    - **Note**: this setting is required to be true if you want to perform a bulk swap of Pokemon from one generation to another.
- Enable backup injection:
    - When saving a edits made to an SD save and the game cart is inserted (DS/3DS) or installed (3DS), provides an option to copy the save over the save in the cartridge/installed title
    - This setting is turned **off** by default
- Use Save info:
    - Instead of using some information like the TID or SID from the defaults settings, PKSM will attempt you pull the information from your save file and use it for generating Pokemon.
    - This setting is turned **off** by default.
- Use ExtData:
    - PKSM 6.0.0 introduced the usage of ExtData for bank data, that way backups can easily be done through Checkpoint.
    - If you don't know what you're doing, don't touch this option; it is provided solely for people with unique setups or issues.
    - This setting is turned **on** by default
- Randomize music:
    - If you have music on your SD card located under `sdmc:/3ds/PKSM/songs` it will play the songs in a random order, rather than playing it in order of title.
    - If you have no music on your SD card, this setting will not do anything.
    - This setting is turned **off** by default.
- Show backups:
    - Enabling this setting makes PKSM show the backups that it creates in the save select screen.
    - This may cause some startup lag
    - This setting is turned **off** by default
- Automatically Update PKSM
    - Enabling this settings makes PKSM check for application and Mystery Gift database updates each time you open it.
    - This setting is turned **on** by default.
- Extra Saves:
    - See the [Extra Saves](#extra-saves) section below for information on this option
- Title IDs
    - ?

## Extra Saves
Using the menu introduced in PKSM 7.0.0, it is possible to configure PKSM to edit a save from anywhere on the SD card. In order to do this, you must direct PKSM to the save file (not any possible ROM) using the file selector provided.

Upon selecting this option you will be presented with a screen that looks similar to the game selection screen, where you choose which game you want to add/remove an extra save for.

<p align="center"><img src="./screenshots/extra-saves-groups.png" /></p>

Once you have chosen a game you will see a screen similar to below

<p align="center"><img src="./screenshots/extra-saves-game.png" /></p>

To configure a new extra save for PKSM to list, press `A`. This will bring up a list of the contents of your SD card. Just navigate to the save file and select it.

To delete a configured extra save, scroll through the list on the bottom screen until it's highlighted and press `X`.

Once you're done adding or removing extra saves, just back out to the Settings screen and continue where you left off.

To edit your extra save, pick the game on the game selection screen then select the save from the list of files.

> When trying to load the save to edit, if the extra save's game is not the inserted cart or installed to the 3DS's Home Menu, press `Y` to bring up the Absent Games screen.
