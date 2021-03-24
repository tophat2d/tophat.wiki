This article will cover, how to use the cli tool made to interact better with the engine and then show, how you can work without it.

Getting the tool on windows, download it from [here](link). On linux, you can download it from [here](link), or install it using `curl link.sh | sh`.

## installing tophat

To install tophat, you firstly need to get the archive. You can donwload it [here](link), or just type `tophat get` on linux and `tophat.bat get` on windows.

When you have the archive, run: `tophat install [ path to the archive ]` on linux and `tophat.bat install` with the archive named `tophat.zip` in the same directory as you run the script on windows. Run it with appropriate permissions.

This will install it. I recommend puting the tool somewhere to the path.

## update

`tophat update`

## initialazing games

`tophat init`

## run games

`tophat run`

## package games

`tophat package [ platform windows/linux/all ] [ name of the game ]`

This will package your game.

## using tophat without the tool

If you don't want to use this tool, you don't have to.

Instead of running `tophat init`, you can copy tophat/umka to your game's directory. All libraries are located there. To run the game, copy either bin/tophat or bin/tophat.exe (according to your platform) and then run `./tophat(.exe) debug`. To package your games, create a folder with to which you will copy all your game assets excluding the tophat binary. Name it `yourgame.dat` then add tophat binary to the same folder your game is in and name it `yourgame`.