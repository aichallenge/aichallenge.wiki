## Bot Input

**Parameter Information:**  
At the start of a game, each bot is passed general parameters about the game, this begins with "turn 0" on its own line. Parameters will then be passed on separate lines with the following format:

    type value

The type of a value is determined by the parameter type. Currently all values, except for `player_seed`, are 32bit signed integers. `player_seed` is a 64bit signed integer. If the bot encounters an unknown parameter it should treat the value as an opaque string and not try to parse it in any way.

The set of parameter types may be added to the spec in the future, but none will be removed once they have been added. Here is the current list of parameters that will be passed to the bots:

    "loadtime"       # in milliseconds, time given for bot to start up after it is given "ready" (see below)
    "turntime"       # in milliseconds, time given to the bot each turn
    "rows"           # number of rows in the map
    "cols"           # number of columns in the map
    "turns"          # maximum number of turns in the game
    "viewradius2"    # view radius squared
    "attackradius2"  # battle radius squared
    "spawnradius2"   # food gathering radius squared (name is an unfortunate historical artifact)
    "player_seed"    # seed for random number generator, useful for reproducing games

All numbers are a string representation of the number.

Once all parameters have been passed you will receive "ready" on a separate line, at which point you are free to set up for as long as the loadtime specifies.

**Turn Information:**  
Each following turn begins with one of the following lines:

    turn turnNo
    end

"end" indicates that the game is over, the winner of the game will receive information for the final state of the game following this, should they wish to use it for local testing.

If the game is over, bots will then receive two lines giving the number of players and scores in the following format:

    players noPlayers
    score p1Score ... pnScore

You are then passed information about the squares you can currently see with the following format:

    w row col                            # water
    f row col                            # food
    h row col owner                      # ant hill
    a row col owner                      # live ant
    d row col owner                      # dead ant

The end of input for a turn is indicated by receiving "go" on its own line.

You are always passed information as though you are player zero, the first enemy you see always appears as player one, and so on. This helps to ensure that you do not know how many players started in the game.

Information about a water square will only be sent the first turn in which it is visible by one of your live ants (to reduce the amount of data transferred).

You will be passed information for live ant, food and hill squares every turn they are within sight of one of your live ants. Food and hills do not move.  They will be sent every turn.  If a food is gathered or a hill is razed out of your view radius, you will not be notified.  When your ant move back into range it will not receive any info about missing food or razed hills.

Information is given for ants that died during the collision or battle resolution of the previous turn if it is in a square currently visible by one of your live ants.  Information is always given about your own dead ants even if you can't see the square.  These are merely for your information if you wish to use them, they can otherwise be thought of as land and moved into that turn.

**Sample Input:**  

    # [ { "embedded": true, "decorated": false }, 200, 200, {} ]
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
    m ......%..b..1.......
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

Below is sample input for player 'a' in the above game:

    turn 0
    loadtime 3000  
    turntime 1000  
    rows 20  
    cols 20  
    turns 500  
    viewradius2 55  
    attackradius2 5  
    spawnradius2 1  
    player_seed 42
    ready  

    turn 1
    f 6 5
    w 7 6
    a 7 9 1 
    a 10 8 0
    a 10 9 0
    h 7 12 1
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

### Fog of War

Each bot is passed a parameter at the start of the game indicating the square of each ants visibility, which is how far each ant can see around them. At the moment this is set at 55, giving a view radius of approximately 7.4. 

Each turn you are only given current information for the squares that your live ants can currently see.

### Distance

Distances are used for the view radius, attack radius and spawn radius.  You are given the radii squared in order to avoid floating point numbers and keep to integers.

Distances are calculated using the Euclidean metric, which gives the straight line distance between two points. For two locations $a$ and $b$, this can be calculated as follows:
 
$ dr = min(abs(a.row-b.row), \text{ rows}-abs(a.row-b.row)) $
$ dc = min(abs(a.col-b.col), \text{ cols}-abs(a.col-b.col)) $
$ distance(a, b) = \sqrt{{dr}^2 + {dc}^2} $

Two locations $a$ and $b$ are considered to be within a distance of $r$ if $distance(a, b) \leq r$.