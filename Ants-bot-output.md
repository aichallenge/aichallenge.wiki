### Bot Output

Once the bot has been passed the parameters at the start of the game and it has finished setting up, it is to indicate this to the engine by outputting "go" on its own line.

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