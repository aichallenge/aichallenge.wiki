As everyone knows, there have been a number of possible battle resolutions being thrown about, below is a (hopefully) intuitive explanation of each along with the types of strategies they encourage and a few examples. 

Each resolution option has been given a name that is meant to somewhat describe the way battles are resolved, rather than referring to them numerically.

First of all, for each ant \(a\), define \(enemies(a)\) to be the number of enemies of \(a\) within the attack radius, similarly \(friends(a)\) to be the number of friends of \(a\) within the attack radius, not including \(a\) itself.

** Power Option ** (old option 1)  
For each ant \(a\) with \(enemies(a) > 0\) enemies within the attack radius: \(a\) lives if it has a greater power than all its enemies within the attack radius.

** Iterative Closest Option ** (old option 2)  
Iteratively kill enemy ants that are closest together until no ants remain within 

** Support Option **  
For each ant \(a\): \(a\) lives if \(friends(a) \geq enemies(a)\)

** Damage Option **  
Each ant \(a\) with \(enemies(a) > 0\) enemies within the attack radius, \(a\) distributes \(\frac{1}{enemies(a)}\) damage to each enemy within the attack radius. An ant lives if it receives less than 1 damage for that turn.