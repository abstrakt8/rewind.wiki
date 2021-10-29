## I'm stuck at the loading screen
Try running it as admin and when the Windows Firewall asks for permissions, enable them.

## How to change the osu! Folder location?
As of now edit the path of the "rewind.cfg" file or just delete it.

## The replay does not get loaded

* Make sure that you own the beatmap
* Very old beatmaps (with `beatmapVersion < 6`) are not supported yet
* Some 2B beatmaps can also not be loaded

## The audio is really out of sync after seeking

Yes, this often happens with `.mp3` files with variable bit rate. As of now use something like Audacity to convert the `.mp3` to have a constant bit rate.

## Rewind calculates different number of misses / 100s / 50s!

Unfortunately osu! stable gameplay can not be matched with 100% accuracy since I do not have access to the osu! stable source code. I will try to improve the gameplay simulation as best as I can.

## I have another question!
Please join the [osu! University Discord](https://discord.com/invite/QubdHdnBVg) and ask us there! Provide us as much information as possible, e.g., operating system, app version, log files, screenshots...