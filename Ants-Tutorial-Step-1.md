Step 1: Avoiding collisions
---------------------------

### The Plan

In order to prevent collisions, we will need to do a few things:

* prevent ants from moving onto other ants
* prevent 2 ants from moving to the same destination
* track information about where all our ants are going

### The Implementation

To track information about where ants are moving, we are going to use a dictionary (a.k.a. hashmap, association array, javascript object).  Each key of the dictionary will be a location and each value will be the ant that is moving to that location.  A location will be a tuple (a.k.a. list, array) of values, the row and column of the map.  We can then check the list before making a move to ensure we don't move 2 ants to the same spot.  Every time we move an ant, we need to be sure to update the list.

This check will come in handy later in the tutorial, so we will make a function to do moves for us and do the check in that function.  It will return a boolean (true or false) to let us know if the move worked.

### The Code

We'll trim down the starter bots comments and put the new code in:

<div class="sync">
<div class="tab" title="Python">
```python
    def do_turn(self, ants):
        # track all moves, prevent collisions
        orders = {}
        def do_move_direction(loc, direction):
            new_loc = ants.destination(loc, direction)
            if (ants.unoccupied(new_loc) and new_loc not in orders):
                ants.issue_order((loc, direction))
                orders[new_loc] = loc
                return True
            else:
                return False

        # default move
        for ant_loc in ants.my_ants():
            directions = ('n','e','s','w')
            for direction in directions:
                if do_move_direction(ant_loc, direction):
                    break
```
</div>
</div>

*(Note: Make sure you get the indentation correct.  In Python, indentation determines the code blocks or scope, so it has to be correct.)*

The `do_move_direction` takes an ant location (a tuple of (row, col) ) and a direction ( 'n', 'e', 's' or 'w' ) and tries to perform the move.  This function is located inside a class method (which is also a function) and is okay to do in python.  (If you are writing in another language, you may need put the function somewhere else.)  We are using some predefined functions from the starter bot to help us:

* `ants.destination` takes a location and a direction and returns the destination location for us.  It takes care of the map wrapping around so we don't have to worry about it.

* `ants.unoccupied` takes a location and let's us know if we can move there.  This is better than the previous `ants.passable` because it will not allow us to step on food or other ants.

The `orders` dictionary is used to track what moves we have issued.  In the if statement we have `new_loc not in orders` which will check the dictionary keys for us and help prevent collisions.

### The Results

Let's run the bot again and see how we do.

    C:\aichallenge>tutorial.cmd
    running for 60 turns
                      ant_count c_turns climb? cutoff food r_turn ranking_bots s_alive s_hills score  w_turn winning
    turn    0 stats:   [1,1,0]     0    [1,1]    -     18    0        None      [1,1]   [1,1]  [1,1]   0     None
    turn    1 stats:   [1,1,0]     0    [1,1]    -     16    1       [0,0]      [1,1]   [1,1]  [1,1]   1     [0,1]
    turn    2 stats:   [2,1,0]     0    [1,1]    -     16    1       [0,0]      [1,1]   [1,1]  [1,1]   1     [0,1]
    ...
    turn   60 stats:   [1,5,0]     0    [1,1]    -     12    1       [0,0]      [1,1]   [1,1]  [1,1]   1     [0,1]
    score 1 1
    status survived survived
    playerturns 60 60

Here is the replay:

    # [ { "embedded": true }, 600, 600, { "speedFactor": 0, "speedFastest": 2, "speedSlowest": 2, "zoom": 1 }, "example_games/tutorial.1.replay" ]

Better, but still not good.  One lone ant got out and got to fight with HunterBot.  We didn't suicide, and that's an improvement.  Plus, we created a helper function that will come in handy later.

### Next

On to <a href="ants_tutorial_step_2.php">Step 2: Gathering Food</a>