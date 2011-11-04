# C# and the Real-Time Debugging and Visualization Trick

![Visual Debugging](http://i.imgur.com/3rDDT.png)

## Quoted from SickBoy7 (aka LouisMartin) in ([this Reddit post](http://www.reddit.com/r/aichallenge/comments/lkaou/how_can_you_debug_your_c_bot_in_visual_studio/c2vbmpk?context=3)):

"Realtime debugging anyone? Here's how I did it and it's simply awesome:

1. Make a dummy bot executable that remotes (WCF) I/O to and from your real bot. No bot logic in the dummy; just 1 thread with (readline console -> send to real bot) and another thread with (request data from real bot -> send to console).

2. Have your real bot files in a WinForm/WCF project; Host the WCF methods to receive from and send to your dummy bot; Then instance all your debugging forms; Then, instead of Application.Run(form), call Playbot and add in the loop of this function an Application.DoEvents() so your forms stays alive.

That's the basic of it. Run your real bot in your IDE and whenever you run a game with the Py engine, your real bot gets into the action and you can debug at will. Just make sure you modify the Py engine code to get rid of the Turn timeout check if you want to be able to pause/breakpoints and trace. If you don't, the game engine marks you as Timeout and it's game over.

It's arguably a lot of work, but it pays off pretty well when you have the setup running. 
Depending on the algo you plan to implement, being able to render bitmap of your data/maps on the fly and display them in a picturebox.image (with Zoom set as SizeMode) is pretty neat.

EDIT: Don't forget to maintain and test your real real bot (the real console one; the one you'll submit for the contest) from time to time. Having some code specific to your 'WinForm bot' in your bot files is to avoid as much as possible, but if you need to do it: have those lines in #IF VISUALBOT #ENDIF with VISUALBOT defined only in your WinForm bot project properties."

## Any questions can be asked in the original Reddit post.