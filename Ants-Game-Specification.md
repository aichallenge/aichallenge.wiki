* [[Ants Turns and Phases]]
* [[Ants Scoring]]
* [[Ants Cutoff Rules]]
* [[Ants Ant Spawning]]
* [[Ants Food Spawning]]
* [[Ants Battle Resolution]]
* [[Ants Bot Input]]
* [[Ants Bot Output]]
* [[Ants Map Format]]
* [[Ants Replay Format]]
* [[Ants Focus Battle Resolution]]

****
    # [ false, 200, 200 ]
    rows 10
    cols 10
    players 2
    m ..........
    m .%%.......
    m .%a.......
    m ..........
    m .*..*..*..
    m ..*..*..*.
    m ..........
    m .......b%.
    m .......%%.
    m ..........

In order to ensure that people are able to see how well their bot performs relative to the other people who decide to participate in the contest, we encourage people not to share code that specifically implements anything related to the moves a bot would make until final submissions are closed. 

It is still alright, in fact highly encouraged, for people to share strategy ideas and general tools that people can use, both to improve their bot or enable easier development and debugging.

### Distance

Distances are calculated using the Euclidean metric, which gives the straight line distance between two points. For two locations \(a\) and \(b\), this can be calculated as follows:
 
\[ dr = min(abs(a.row-b.row), \text{ rows}-abs(a.row-b.row)) \]
\[ dc = min(abs(a.col-b.col), \text{ cols}-abs(a.col-b.col)) \]
\[ distance(a, b) = \sqrt{{dr}^2 + {dc}^2} \]

Two locations \(a\) and \(b\) are considered to be within a distance of \(r\) if \(distance(a, b) \leq r\).

## More Information

If you have a question about the game mechanics, you may ask in the [forums](http://ai-contest.com/forum/), in the #aichallenge IRC channel on Freenode, or go straight to the contest's [source code](https://github.com/aichallenge/aichallenge).