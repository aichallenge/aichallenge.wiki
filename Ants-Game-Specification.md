Detailed description of the mechanics for Ants.

# Overview
Ants is an n-player simultaneous game where each player controls a set of ants on a rectangular grid with the edges wrapped and a fog of war. The objective is to have the highest score at the end of the game, which is achieved by killing the most enemy ants and trying to be the last remaining colony.

Each turn the players are allowed to move any number of their ants either north, east, south or west.  Enemy ants that land too close are automatically engaged in battle, and a food square with ants close enough after battle will either spawn into an ant or disappear, depending on whether there is a conflict.

A players bot is a program written in a language of their choice that communicates with the game engine via standard input and output channels.

In order to ensure that people are able to see how well their bot performs relative to the other people who decide to participate in the contest, we encourage people not to share code that specifically implements anything related to the moves a bot would make until final submissions are closed. 

It is still alright, in fact highly encouraged, for people to share strategy ideas and general tools that people can use, both to improve their bot or enable easier development and debugging.

# Maps
A map consists of a rectangular grid. Each square can be land, water, food, a live ant or a dead ant. The edges of the map are wrapped, meaning if you walk off the top of the map, you will appear at the bottom, or if you walk off the right, you will appear on the left, assuming water doesn't block your path.

A map file is like an ordinary text file, except the extension is ".map" rather than ".txt", with the following format:
    rows noRows
    cols noCols
    players noPlayers
    m [.%*abc] 

**Sample Map:**
    rows 20 
    cols 20 
    players 2
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m .....*..............
    m ......%..b..........
    m ....................
    m ....................
    m ........aa..........
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................

# Map Generator
Maps are generated randomly using a program which is designed to try and result in interesting games while not allowing for people to hard code strategies.

There are currently no further restrictions on what form the map generator for the final contest will take, more information will be made available as it is known.

# Bot Input
**Parameter Information:**  
At the start of a game, each bot is passed general parameters about the game, this begins with "turn 0" on its own line. Parameter will then be passed on separate lines with the following format:
    type value

All values are integers and the possible parameter types are:
    "loadtime"       # in milliseconds
    "turntime"       # in milliseconds
    "rows"           # number of rows in the map
    "cols"           # number of columns in the map
    "turns"          # maximum number of turns in the game
    "viewradius2"    # view radius squared
    "attackradius2"  # battle radius squared
    "spawnradius2"   # spawn radius squared

Once all parameters have been passed you will receive "ready" on a separate line, at which point you are free to set up for as long as the loadtime specifies. Once you have finished setting up, you are to output "go" on its own line.

**Turn Information:**  
Each following turn begins with one of the following lines:
    turn turnNo
    end

"end" indicates that the game is over, the winner of the game will receive state information for the final state of the game.

If the game is over, bots will then receive two lines giving the number of players and scores in the following format:
    players noPlayers
    score p1Score ... pnScore

You are then passed information about the squares you can currently see with the following format:
    f row col                            # food square
    w row col                            # water square
    a row col owner                      # live ant square
    d row col owner                      # dead ant

The end of input for a turn is indicated by receiving "go" on its own line.

Information about a water square will only be sent the first turn in which it is visible by one of your live ants. You will be passed information for live ants and food squares every turn they are within sight of one of your currently live ants. 

Information is given for ants that died during the battle resolution of the previous turn if it is in a square currently visible by one of your live ants. These squares are merely for your information if you wish to use them, they can otherwise be thought of as land and moved into that turn.

**Sample Input:**  
Below is sample input for player 'a' in the above game:
    turn 0
    loadtime 2000  
    turntime 2000  
    rows 20  
    cols 20  
    turns 500  
    viewradius2 93  
    attackradius2 6  
    spawnradius2 6  
    ready  

    turn 1
    f 6 5
    w 7 6
    a 7 9 1 
    a 10 8 0
    a 10 9 0
    go  

    end
    players 2
    score 1 0
    f 6 5
    d 7 8 1 
    a 9 8 0
    a 9 9 0
    go  

Below is sample input for player 'b' in the above game, starting from the first turn:
    turn 1
    f 6 5
    w 7 6
    a 7 9 0 
    a 10 8 1
    a 10 9 1
    go  

    end
    players 2
    score 1 0
    go

# Bot Output
Once the bot has been passed the parameters at the start of the game and it has finished setting up, it is to output "go" on its own line to the engine.

Each bot may move any number of their ants each turn either north, east, south or west, provided the destination square is not water. Each move should be on a separate line with the following format:

    o row col direction

Grid indexes start from zero and directions are to be passed as either 'N', 'E', 'S' or 'W'. At the end of each turn, bots are to output "go" to indicate to the engine that it has finished issuing moves. 

**Sample Output:**  
Below is sample output from player 'a' in the above game:
    go  
    o 10 8 N 
    o 10 9 N
    go  

Below is sample output from player 'b' in the above game:
    go  
    o 7 9 W 
    go  

# Distance
Distances are calculated using the Euclidean metric, which gives the straight line distance between two points. For two locations \(a\) and \(b\), this can be calculated as follows:
 
\[ dr = min(abs(a.row-b.row), \text{ rows}-abs(a.row-b.row)) \]
\[ dc = min(abs(a.col-b.col), \text{ cols}-abs(a.col-b.col)) \]
\[ distance(a, b) = \sqrt{{dr}^2 + {dc}^2} \]

Two locations \(a\) and \(b\) are considered to be within a distance of \(r\) if \(distance(a, b) \leq r\).

# Fog of War
Each bot is passed a parameter at the start of the game indicating the square of each ants visibility, which is how far each ant can see around them. At the moment this is set at 96, giving a view radius of approximately 9.8. 

Each turn you are only given current information for the squares that your live ants can currently see, every other square is marked as unseen with '?'.

# Water Blocking
Only movement is blocked by water. Ants can see, battle and spawn over water. If a bot issues a move for an ant onto water, it is considered an invalid move and therefore ignored.

# Turns
Once each of the bots has indicated it has finished setting up, the game engine performs the following steps repeatedly:

1. Send the game state to the players.
2. Receive orders from the players.
3. Update the game state.
4. Check for endgame conditions.

There is a specified maximum turn limit. At the time of this writing, the maximum is undecided, but will be available when it is. The intent is to have this number nailed down later in the contest period.

A *turn* is defined as the above steps. They are performed up to the maximum number of turns times and then the game stops. 

# Game State Update
After receiving complete lists of commands from the players, the engine then updates the game state, advancing the game to the next turn. This happens in four phases: movement, collision resolution, battle resolution, and spawn resolution.

If a bot issues an invalid move, it is just ignored. Attempting to walk an ant onto water is considered to be an invalid move.

## Collision Resolution
If more than one ant is in a square once all moves have been made, each of these ants automatically dies.

## Battle Resolution
If there are opponent ants within the attack radius of an ant, the ants automatically engage in a battle, even over water. The attack radius is currently set at \(\small \sqrt{6}\). The process for checking which ants live or die is outlined below:

**Battle Option 1:**
First count up how many enemies each ant has around them within the battle radius. An ant dies if it has at least as many enemies in range as any of those enemies in range have.

If it helps to make that any clearer, let \(enemies(x)\) be the set of enemies within the battle radius for ant \(x\). An ant \(a\) dies from battle if \( \exists b \in enemies(a) \text{ } st \text{ } enemies(b).size \leq enemies(a).size \).

**Battle Option 2:**
Iteratively remove the closest enemy ants that are within the battle radius from each other until no enemy ants remain within range of each other.

## Spawn Resolution
If a food square has ants from more than one player within the spawn radius of it, it disappears. If a food square has ants from a single player within the spawn radius of it, the food square spawns into an ant for that player. The spawn radius is currently set at \(\small \sqrt{6}\).

# Endbot Conditions

Any of the following conditions will cause a player to finish participating in a game:

 * The player has no live ants left remaining on the map.
 * The bot crashed.
 * The bot exceeded the time limit without completing its orders.
 * A bot attempts to do something that the tournament manager deems a security issue and is disqualified.

If a player stops participating due to a crash or timeout, their ants remain on the board, can still collide and battle with other ants, and spawn new ones with food squares. Their ants just don't make any future moves and opponents aren't explicitly told those ants are no longer moving.

# Endgame Conditions

Any of the following conditions will cause the game to end:

 * The turn limit is reached.
 * No more than one of the players is still participating in the game.
 
# Scoring
Each ant is worth an equal number of points. When an ant is dying from a battle, all enemy ants within the attack radius of that ant get an equal proportion of these points, which are then given to the ants owner.

If an ant belonging to a bot that is no longer participating in the game contributes to the death of an enemy ant, that ant is assigned its fair share of points, but those points aren't passed to its owner, they disappear from the game.

If the game ends before the maximum number of turns are reached, the last surviving bots gets an equal proportion of a food bonus, which consists of all food squares currently on the map as well as all food squares that would have spawned in the remaining turns.

At the end of the game, each player is ranked based off the final scores, with a tie resulting in each player having the same ranking. The difference in scores is not reflected in the general ranking of bots, only your relative position for each game.

# Visualizer Input

The replay files are made up of 4 components: a version identifier, parameters, the map and the actual replay data. Comments are allowed on new lines only and start with '#'. To parse a line the following steps must be perfomed:

1. Trim the line (remove leading and tailing white-space).
2. Ignore the line if it starts with a # and continue at 1. with the next line.
3. Tokenize the line with any number of whitespace as the delimiter.
4. Apply a lowercase conversion on the first token (token[0]) which will always be a keyword.
5. The meaning of the tokens[1..n] depends on the keyword used.

**Basic keywords in order of appearance:**

 * *v ants \<uint version identifier\>* The specification version the file was produced for. This is currently 'v ants 1'. If you write an engine that outputs a different format, document it here, possibly with a reference to the version it is based off. If you write a visualizer and encounter an unknown version you should just exit with a hint to the user. The *v* keyword is followed by number of
 * *players \<uint player count\>* This sets up the number of players in the replay. It can be anywhere from 1 to 26. This keyword is followed by the parameter list.
 * *\<parameter name\> \<value\> Parameters can have arbitrary names and are meant for an easy extension of the format. There are two rules to it. A parameter keyword (in lowercase) must not match any of the other fixed keywords *v*, *m*, *f* and *a* or be redefined with different value types. Per player keywords start with *player\<n\>*. So player1 is not a valid parameter keyword in itself. player1name is. For currently defined parameters see below. The visualizer can skip any keyword it does not understand as they are all optional!
 * *m \<map row\>* This defines a map row in ASCII graphics. The length of the first map row a visualizer encounters defines the width of the map. Any subsequent rows must match. The total number of map rows defines the height of the map. The engine writes the map rows after all the parameters are defined. The used characters in maps are: . = land, % = water, * = food. If a player has a starting ant, instead of '.' the map will show a letter from 'a' to 'z' = player 1 to 26. These spawns and the food locations are not authorative for the visualizer, but can be used as a preview in a replay browser application. A visualizer should only use the wall information. The map is followed by the list of food.
 * *f \<row\> \<col\> \<start turn\> \<optional end turn\>* All the food that appears and disappears in the course of a match has a *f* line. As common praxis with string and array operations, \<start turn\> will be the first turn in which the food item is visible to the ants and <\end turn\> is the first turn in which the food has been turned into an ant or disappeared (due to two ants close to it). If the food 'survived' till the end of the match there will be no fourth argument to *f*. Turns start at 0, so the literal 'turn 1' will become 0.
 * *a \<owner\> \<start row\> \<start col\> \<start turn\> \<direction list\>* After the food is defined, the ants come into play. Like the food each ant has a single line telling its whole story. \<owner\> is an integer starting at 0 for player 1. \<start row\> and \<start col\> set the location and <\start turn\> in which turn it starts to exist. Note that you can find food converted to ants, by looking up the location and match the food's \<end turn\> with the ant's \<start turn\>. The \<direction list\> defines what the ant did and how long it lived. Each character is either '-' = do nothing or a move order ('n', 'e', 's', 'w') for a turn starting with \<start turn\>. The ants are followed by the player scores.
 * *s \<score in turn 0\> \<score in turn 1\> \<score in turn 2\> ... \<score after last turn\>* There will be exactly as many *s* lines as there are *players*. The first line is for player 1, the second for player 2 and so on. Each value on the line sets the player's score for the start of a turn. If a player crashed before completing its first turn there will be one score entry (usually 0). If a player survived a 200 turns game, there will be 201 values including the end game score. A reason why a certain player did not make it to the end may be given in the parameter list (see below). The scores are the only values that must be parsed as floating point numbers. An engine may output them in any precision, but should avoid a high number of digits to keep the file size small. For example the last score value for each player can be of higher precision than the others. It is an error if the number of *s* lines does not match *players*.

**Optional parameter keywords:**

As stated above the optional parameters are settled between the *players* and *m* keywords. Actually *players* is sort of a parameter, but it is important enough to be a requirement. There are two basic kinds of parameters: The ones that start with player<N>... set a per player option, the others set general information. The parameter list ends when the first *m* keyword is encountered. At this point you can check the length of the string argument to *m*, to set up the map width before moving on to parsing it.

 * *player\<N\>status \<status\>* This explains what happened to a player at the end of its *s* line. Status could be any string with spaces. The following predefined strings don't have to be displayed literally. 'timeout' could be displayed as '... did not respond in time' or '... timed out': 'timeout' = the bot did not respond in time and was disqualified, 'crash' = the bot program crashed, 'eliminated' = no ants survived. 'survived' = the bot survived to the end of the game. Other status messages could also be used and must be displayed literally. E.g.: 'The bot tried to install a root kit'.
 * *player\<N\>name \<name\>* The player name can be any string, just like the status. '#' and spaces are explicitly allowed for the purpose of the replay file. When displaying names or status, keep in mind that you need to escape '\' characters to avoid unwanted special formatting. The default player name is 'player n'.
 * *player\<N\>color \<html color code\>* The replay file can set player colors in html notation. This is either #rrggbb or #rgb where r, g and b are upper- or lowercase hexadecimal digits. A visualizer must be prepared to select default colors for the players if the replay lacks them. An example can be found here [[http://martin.ankerl.com/2009/12/09/how-to-create-random-colors-programmatically/]]
 * *player\<N\>submitid \<id\>* Each ant bot code submitted to the contest is assigned a unique id. For reference this can be included in the replay. In case player's submissions are made available after the contest, the id from a downloaded replay can be used to find the code.
 * *gameid \<id\>* For games that are listed in a database this is the lookup id.
 * *gamelocation \<url\>* The original context and visualizer for this replay if it comes from the internets. An example would be 'http://ai-contest.com/ants/visualizer.php', but TCP server URLs are also encouraged.
 * *gameidparam \<parameter name\>* The name of the URL request parameter to use for the game id. In conjunction with *gameid* and *gamelocation*, the complete URL is restored to: *gamelocation*?*gameidparam*=*gameid*
 * *turns \<turn limit\>* The turn limit that the match was going for. It can - of course - have ended earlier.
 * *turntime \<turn time\>* The time (in ms) a bot can use each turn before it would be disqualified.
 * *loadtime \<load time\>* Suplimentary time (in ms) ahead of the game that was used for the bots to load up. This can be used for debugging possible turn 1 crashes.
 * *viewradius2 \<view radius^2 \>* The used view radius (squared) as described in the rules. (If this was 81 the effective view radius is 9.)
 * *attackradius2 \<attack radius^2 \>* The used attack radius (squared) as described in the rules.
 * *spawnradius2 \<birth radius^2 \>* The radius (squared) within which food is converted to ants of the same color.
 * *antvalue \<bounty\>* The score value for a dying ant.

**Example file:**

    # The version comes first, but we can have a comment here, maybe even a unix style '#!/usr/local/bin/visualizer'
    v ant 1
    # empty lines are ok anywhere
    
    players 3
      # indentation can be used and the order of parameters is not strict
      player1name phil
      player3name bill
      player2name gill
    gameid 12
    gamelocation http://ai-contest.com/ants/visualizer.php
    gameidparam game_id
    turns 200
    turntime 500
    loadtime 2000
    # set the radii to 10, 3 and 2
    viewradius2 100
    attackradius2 9
    spawnradius2 4
    antvalue 1
    # define the map, only '%' are important
    m ..%%*.
    m %a..b.
    m %...%%
    m *.c%*.
    f 0 4 0
    # this food item disappears in turn 4
    f 3 0 0 4
    f 3 4 0
    # this food item spaws in turn 2
    f 0 1 2
    # player 1 has an ant that moves around a little and lives for 5 turns
    a 0 1 2 0 sense
    # player 2 has an ant that does nothing
    a 1 1 5 0 -----
    a 2 3 2 0 wnee-
    # this is an ant that spawns from the disappearing food in turn 4
    a 2 3 0 4 w
    s 0 1 2 3 4 5 10.2 12.3
    s 0 1 2 3 4 5.5 6 8
    # player 3 is out of the game after five turns
    s 0 1 2 3 4 5

# More Information

If you have a question about the game mechanics, you may ask in the [forums](http://ai-contest.com/forum/), in the #aichallenge IRC channel on Freenode, or go straight to the contest's [source code](https://github.com/aichallenge/aichallenge).