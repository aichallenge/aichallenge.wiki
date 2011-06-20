There have been a number of possible battle resolutions being thrown about, below is a (hopefully) intuitive explanation of the ones still being considered, the types of strategies they encourage and a few examples. 

## Resolution options
Each resolution option has been given a name that is meant to somewhat describe the way battles are resolved. Next to the name is the arguments for the engine to use the attack option.

** Occupied option ** `--attack occupied`  
An ant lives if it has less enemies in range than each of those enemies have in range.

** Iterative Closest Option ** `--attack closest`  
Iteratively kill enemy ants that are closest together until no ants remain within the attack radius of each other.

** Support option ** `--attack support`  
An ant lives if it has at least as many friends than enemies within the attack radius.

** Damage option ** (current default) `--attack damage`  
An ant with enemies in range distributes 1 point of damage split evenly among those enemies. An ant then lives it it receives less than 1 full point of damage in a turn.

## Properties of the possible resolution options
** Bunching ants up **  
People already have the incentive to spread their ants out as much as possible in order to get to food squares fastest and increase the proportion of the map they can currently see. 

Some of us think it would be much more interesting if there was balance involved here, which the occupied, support and damage options provide, as you want to get as many ants as possible into each battle. Whereas with the iterative closest option you don't want more than one ant involved in a conflict, encouraging you to spread your ants out and giving no balance.

** Interesting battles **  
A large component of the game, and perhaps the most interesting thing to watch, is the battles, so it would be good if they were both visually and strategically interesting. 

With the iterative closest option, you only want one ant per battle, so really once you come across an enemy, you will both probably just kamakazee one ant into each other at a time, and doing so without much strategy involved.

With the occupied, support and damage options, you want to get lots of ants into each battle and not necessarily fight enemies at the first opportunity, it is much more likely that the ants are going to want to dance around slowly picking each other off with an improved death ratio.

** Cooperation **  
Part of the point of having a game with more than two players is so that players can cooperate with each other to mutually improve their relative positions in the game. 

If the resolution option takes into account the number of enemies of an ants enemies, then a greater level of cooperation with individual attacks become possible. For example, consider the following situation:  
    ...a.b.c...
With the occupied and damage options, a and c work together to kill b, whereas with the iterative closest and support options, all three ants die. 

** Ability to correctly determine the outcome of battles **  
Depending on the resolution option, the view radius may need to be something related to the attack radius in order to ensure people can correctly determine the results of the possible moves they and their enemies close by might make.

For the support option, the view radius must be greater than the attack radius.

For the occupied and damage options, the view radius must be greater than double the attack radius.

For the iterative closest option, it's possible that that you may not be able to correctly determine the outcome of possible moves, although such situations should be extremely rare, if they ever happen at all.

** Ability to understand **  
It is important that people, even beginners, are able to understand the option chosen, if people are unable to grasp what is going on, they will give up quickly in frustration. The support option is probably easiest to understand, followed by the damage and iterated closest options, then most people have trouble grasping the occupied method on their first look.

## Examples
Below are a few examples showing the outcome of the different resolution options. Please that only a portion of the map is shown, hence the edges do not wrap. These examples were created using the `ants/battle_sim.py` script, and use an attack radius of \(\small \sqrt{6}\).

** Example 1 **  

    initial position: 
    ..a.b.c..

    occupied:
    ..a...c..

    closest:
    .........

    support:
    .........

    damage:
    ..a...c..

** Example 2 **  

    initial position: 
    %%%%%%
    .a.b..
    .a%%%%
    %%%...

    occupied:
    %%%%%%
    .a....
    .a%%%%
    %%%...

    closest:
    %%%%%%
    ......
    .a%%%%
    %%%...

    support:
    %%%%%%
    .a....
    .a%%%%
    %%%...

    damage:
    %%%%%%
    .a....
    .a%%%%
    %%%...

** Example 3 **  

    initial position: 
    .b.
    a.a
    .a.

    occupied:
    ...
    a.a
    .a.

    closest:
    ...
    ...
    .a.

    support:
    ...
    a.a
    .a.

    damage:
    ...
    a.a
    .a.

** Example 4 **  

    initial position: 
    %%bb%%
    %%..%%
    %aaaa%

    occupied:
    %%..%%
    %%..%%
    %aaaa%

    closest:
    %%..%%
    %%..%%
    %a..a%

    support:
    %%..%%
    %%..%%
    %aaaa%

    damage:
    %%..%%
    %%..%%
    %aaaa%


** Example 5 **  

    initial position: 
    %%bbb%%
    %%...%%
    %aaaaa%

    occupied:
    %%...%%
    %%...%%
    %aa.aa%

    closest:
    %%...%%
    %%...%%
    %a...a%

    support:
    %%...%%
    %%...%%
    %aaaaa%

    damage:
    %%...%%
    %%...%%
    %aa.aa%

** Example 6 **  

    initial position: 
    %%bbb%%
    %%...%%
    %aa.aa%
    %..a..%

    occupied:
    %%...%%
    %%...%%
    %a...a%
    %..a..%

    closest:
    %%.b.%%
    %%...%%
    %a...a%
    %..a..%

    support:
    %%bbb%%
    %%...%%
    %aa.aa%
    %..a..%

    damage:
    %%...%%
    %%...%%
    %a...a%
    %..a..%

** Example 7 **  

    initial position: 
    .b...
    ..c.a
    .....
    .....
    ab...
    ..c.a

    occupied:
    .b...
    ....a
    .....
    .....
    .....
    ....a

    closest:
    .....
    ....a
    .....
    .....
    .....
    .....

    support:
    .....
    .....
    .....
    .....
    .....
    .....

    damage:
    .b...
    ....a
    .....
    .....
    ab...
    ....a

** Example 8 **  

    initial position: 
    a.a.a
    .a.a.
    b.b.b
    .b.b.

    occupied:
    a.a.a
    .....
    .....
    .b.b.

    closest:
    a.a.a
    .....
    .....
    .b.b.

    support:
    a.a.a
    .a.a.
    b.b.b
    .b.b.

    damage:
    a.a.a
    .....
    .....
    .b.b.

** Example 9 **  

    initial position: 
    .c....
    c.....
    .b.a.c
    ......
    .....b

    occupied:
    .c....
    c.....
    ......
    ......
    .....b

    closest:
    .c....
    ......
    ......
    ......
    ......

    support:
    .c....
    c.....
    ......
    ......
    ......

    damage:
    .c....
    c.....
    ...a..
    ......
    .....b

** Example 10 **  

    initial position: 
    a.b.a
    .....
    ..a.b

    occupied:
    a....
    .....
    .....

    closest:
    .....
    .....
    .....

    support:
    .....
    .....
    .....

    damage:
    a...a
    .....
    ..a..
