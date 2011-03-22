As everyone knows, there have been a number of possible battle resolutions being thrown about, below is a (hopefully) intuitive explanation of each along with the types of strategies they encourage and a few examples. 

Each resolution option has been given a name that is meant to somewhat describe the way battles are resolved, rather than referring to them numerically.

** Power Option ** (old option 1)  
For each ant with \(n > 0\) enemies within the attack radius: define their power to be \(power = \frac{1}{n}\). An ant lives if it has a greater power than all its enemies within the attack radius.

** Iterative Closest Option ** (old option 2)  
Iteratively kill enemy ants that are closest together until no ants remain within the attack radius of each other.

** Support Option **  
An ant lives if it has at least as many friends than enemies within the attack radius.

** Damage Option **  
Each ant with \(n>0\) enemies within the attack radius distributes \(\frac{1}{n}\) damage to each of those enemies. An ant lives if it receives less than 1 damage for that turn.