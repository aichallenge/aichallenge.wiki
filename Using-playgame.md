# Getting started with playgame

Download the tools and a starter pack.

Run the following command:

    tools\play_one_game.cmd

A sample game with sample bots will play for 100 turns, and the html visualizer will launch in your browser so you want watch the game. The `play_one_game.cmd` batch file is a sample set of options that you can use with the `playgame.py` utility. On linux, the sheband (#!) in the first line indicates the python interpreter to use. On windows, you will need to associate the extension "py" with python. Python 2.7 is recommended. You can run `playgame.py` directly and pass in the option you would like to use.

## Selecting the Bots

Each game is going to need 1 map file and enough bots to play on it.  Use the `-m` or `--map` option to specify the map file. Pass the bot startup commands in double quotes to playgame like this:

    tools\playgame.py -m tools\maps\symmetric_maps\symmetric_10.map "python tools\sample_bots\python\HunterBot.py" ...

Each bot will play a specific position