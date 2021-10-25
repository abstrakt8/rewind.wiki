# Initial Setup
The first time Rewind is launched you will be greeted with a setup screen in which you are asked to enter your osu! location. If you don’t know where it is then follow these steps:
* Open osu!
* Open the settings (Ctrl+O)
* Click on the "Open osu! folder" button in the "Updates" section.

In order for Rewind to work, the following directories / files will be checked at your given osu! directory: 
* `osu!.db`, `scores.db`
* `Replays`, `Skins`, `Songs` folder

If one of them does not exist, an error message will be shown. 

**[Note]** If you have just recently installed osu!, the “Replays” folder might not exist. In that case, add an empty folder with that name.

**[Note2]** Only works for osu!stable, no support for osu!lazer yet (?).

**[Note3]** The osu! folder check will be done every time Rewind is started. This means that you might be asked to enter the osu! folder location again, if you have moved it to somewhere else.

**[Upcoming]** Using some magic to detect your osu! folder automatically and giving it to you as a suggestion.
