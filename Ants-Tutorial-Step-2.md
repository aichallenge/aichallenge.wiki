Step 2: Gathering Food
----------------------

<div class="toc">

*   <a href="ants_tutorial.php">Setting Up</a>
*   <a href="ants_tutorial_step_1.php">Step 1: Avoiding Collisions</a>
*   <a href="ants_tutorial_step_2.php">Step 2: Gathering Food</a>
*   <a href="ants_tutorial_step_3.php">Step 3: Not Blocking Hills</a>
*   <a href="ants_tutorial_step_4.php">Step 4: Explore the Map</a>
*   <a href="ants_tutorial_step_5.php">Step 5: Attack the Enemy Hills</a>

</div>

### The Plan

We need more than 2 ants to win this game and there's food right next to the starting ant!  Let's try and gather it.  We'll need to move an ant right next to a food item to gather it.  We also want to be smart about it.  Did you notice that HunterBot sent all his ants after one food item in the last game?  That seems like it could be inefficient.

We are going to implement something similar to a priority queue.  We'll make a list of every ant we have, and then see how far it is from every food item.  We'll then sort the list and send each ant after the closest food, but only one ant per food item.  The other ants will be free to do other important things.  We'll also get rid of the stupid default move that came with the starter bot.

### The Implementation

<div style="tab_sync">
<div style="tab_content" title="Python">

To track information about which food item is already being gathered by an ant, we'll need another dictionary.  It will store the location of the target food as the key, and the location of the ant that is gathering the food as the value.  We can then check the target keys to make sure we don't send two ants to the same food.  We will create another helper function to make a slightly different type of move.  Instead of an ant location and a direction, we will give it an ant location and a target location, and the function will figure out the direction for us.

</div>
<div style="tab_content" title="Java">

To track information about which food item is already being gathered by an ant, we'll need another data structure to store location information.  We'll use a HashMap this time, so we can store the location of the target food as the key, and the location of the ant that is gathering the food as the value.  We can then check the target keys to make sure we don't send two ants to the same food.  We will create another helper function to make a slightly different type of move.  Instead of an ant location and a direction, we will give it an ant location and a target location, and the function will figure out the direction for us.

</div>
</div>

### The Code

Create the following function after the `do_move_direction` function:

        targets = {}
        def do_move_location(loc, dest):
            directions = ants.direction(loc, dest)
            for direction in directions:
                if do_move_direction(loc, direction):
                    targets[dest] = loc
                    return True
                    break
            else:
                return False

The `targets` dictionary tracks our food targets and ants.  We are using another starter bot function to help us:

* `ants.direction` takes a location and a destination and returns a list of the closest direction "as the crow flies".  If the target is up and to the left, it will return `['n', 'w']` and we should then try and move our ant one of the two directions.  If the target is directly down, it will return `['s']`, which is a list of one item.

Now replace the default move with this:

        # find close food
        ant_dist = []
        for food_loc in ants.food():
            for ant_loc in ants.my_ants():
                dist = ants.distance(ant_loc, food_loc)
                ant_dist.append((dist, ant_loc, food_loc))
        ant_dist.sort()
        for dist, ant_loc, food_loc in ant_dist:
            if food_loc not in targets and ant_loc not in targets.values():
                do_move_location(ant_loc, food_loc)

Here we have a list, `ant_dist`, which will store every ant to food combination and the distance as a tuple of `(dist, ant_loc, food_loc)`.  The list is built by a nested loop structure to give us every combination.  Next, we sort the list.  Python lists come with some handy functions to do the sorting for us.  To order a tuple, python will compare the first values of each tuple first, then if they are the same, move on to the second value and so forth.  This is why we stored the distance as the first value, to make sure the shortest distances are first in the list.

Next we loop through the sorted list and check to see if we have any free ants that can gather food.  The `food_loc not in targets` check to see if a food item already has an ant gathering it.  The `ant_loc not in targets.values()` checks to make sure the ant hasn't already been given a task.  If an ant is found, we call `do_move_location` and all the direction and collision stuff is already taken care of for us.

### The Results

Let's run the bot again and see how we do.

    C:\aichallenge>tutorial.cmd
    running for 60 turns
                      ant_count c_turns climb? cutoff food r_turn ranking_bots s_alive s_hills score  w_turn winning
    turn    0 stats:   [1,1,0]     0    [1,1]    -     18    0        None      [1,1]   [1,1]  [1,1]   0     None
    turn    1 stats:   [1,1,0]     0    [1,1]    -     16    1       [0,0]      [1,1]   [1,1]  [1,1]   1     [0,1]
    turn    2 stats:   [1,1,0]     0    [1,1]    -     16    1       [0,0]      [1,1]   [1,1]  [1,1]   1     [0,1]
    ...
    turn   60 stats:   [4,6,0]     0    [1,1]    -     6     1       [0,0]      [1,1]   [1,1]  [1,1]   1     [0,1]
    score 1 1
    status survived survived
    playerturns 60 60

Here is the replay:

    # [ { "embedded": true, "game": "2 - Gathering Food" }, 600, 600, { "speedFactor": 0, "speedFastest": 2, "speedSlowest": 2, "zoom": 1 }, "example_games/tutorial.2.replay" ]

Hey, we did pretty good!  All the food that we could see was picked up.  If you look closely at the replay, you can see we still have 3 ants in the hive that can't spawn.  Oops, we better take care of that.  If ants can't get out, they can't help us win.

### Next

On to <a href="ants_tutorial_step_3.php">Step 3: Not Blocking Hills</a>