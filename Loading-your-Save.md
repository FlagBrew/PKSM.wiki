The first screen you'll see after launching PKSM will look similar to the following

<p align="center"><img src="https://i.imgur.com/HeRfuyl.png" /></p>

Of course, your screen may look different based on what games you have on your console.

First move your selection box/cursor (look for the box glowing around the game icon) using the D-Pad.
Once you find the game you wish select a save from, press `A`.

This will direct your control down to the list on the bottom screen, you can navigate this list using your D-Pad.

You'll have a few options which will include:
- `Game Save File` (this is the save file directly from the game)
- `<save file name>` (these will be save files from Checkpoint, loaded by default)

You can press `B` to back out of the game, or you can choose a save file by moving your selection to the save you wish to modify followed by pressing `A`.

It's also possible to load save files for games you currently don't have installed on/inserted in on your console.

To do this, simply press the `Y` button when selecting a game to bring up the absent game save menu.

<p align="center"><img src="https://i.imgur.com/GBcmuL9.png" /></p>

This works the same way as the normal saves screen.

You can additionally receive a save file wirelessly by pressing `X` or tapping the button in the bottom screen.

After a further confirmation, this will put your 3DS in a receiving state, which you can not exit once you receive a save file. Any client that is able to send through TCP on port `34567` is capable to send a save file to PKSM.

For example, using `netcat` (make sure to close the connection with `CTRL+C` on your terminal when you think netcat is done sending the save file, this is not automatic on netcat's side)

```
cat path/to/savefile | nc <console ip address> 34567
```

A client that is already setup to communicate with PKSM is [Checkpoint for Switch](https://github.com/FlagBrew/Checkpoint).

**Note**: in case PKSM loses connection with your client, the modified save file will be saved in `sdmc:/3ds/PKSM/backups/bridge` in case you still want to restore it manually.

### Entering the main menu

Once you select a save file, it will be backed up basing on your configurations and then you'll be brought to the main menu.

Now that you've loaded your save file, it's time to [navigate the menus](#).