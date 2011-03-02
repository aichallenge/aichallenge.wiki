# Using the Tools

So you completed the [[Ants Five Minute Quickstart Guide]] , and you see your name on the leaderboard. Now what? In this guide, you will use the Ants game visualizer to watch two of the sample bots play against each other.

If you have any trouble with this tutorial, please complain on the [forums](http://ai-contest.com/forum/) and we will do whatever it takes to get you off the ground!

## Getting the Tools

If you haven't done so already, download a starter package. Unzip the starter package in a location of your choice. Since we will be using a command-line terminal in this tutorial, it is better to choose a location that is easy to find using a terminal. I chose to unzip my starter package in C:\ants\. This creates a new folder C:\ants\JavaStarterPackage\ which contains all the materials that we need for this tutorial.

## Watch Two Bots Fight

Now it's time to watch two bots fight. For this step, we will have to use a command-line terminal. To open a command-line terminal in Windows, open the "run" dialog, type "cmd", then press the Run button. You should get a black window with a flashing white cursor.

First, go to the starter package that you just unzipped using the following command. If you unzipped your starter package in a location different from C:\ants\, then modify the command accordingly. If you chose a language other than Java, you will also have to modify this command.

    cd C:\ants\JavaStarterPackage\

Next, we will invoke the game visualizer. Don't worry if you don't understand this long command. All you have to do is copy and paste it.

'''java
java -jar tools/PlayGame.jar maps/map7.txt 1000 1000 log.txt "java -jar example_bots/StarterBot.jar" "java -jar example_bots/HunterBot.jar" | java -jar tools/ShowGame.jar
'''

The above command plays a game between two of the sample strategies. Once the game is complete, the visualizer window pops up to play back the game graphically. Hit the play button to watch the game.