# Starter Package Strategy

The starter bots need to be able to do the following things:  

1. Read information from standard input in to a rectangular grid, I propose doing this with a char grid with the following format for information:  

    '.' = land  
    '%' = water  
    '*' = food  
    'a'-'z' = live ant  
    'A'-'Z' = dead ant (may even want to just make these land squares when reading?  

The input format is given on the specifications page, basically at the start of each turn, reset every non-wall square to land, then read in the information as it is given.

2. Calculate the "new location" from moving 'N', 'E', 'S' or 'W' from a specified location with edges wrapped.

3. Calculate the "Euclidean distance" between two locations with the edges wrapped.

4. Give the time since the start of the turn and how much is remaining.

5. Output turns for the ants on a given turn. My basic proposal would be to iterate through the grid moving an ant into the first available square trying 'N', 'E', 'S' then 'W', this means almost anyone that can compile it and make a change should be able to make noticeable improvements almost right away.


