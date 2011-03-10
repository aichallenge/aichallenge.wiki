#Beginner's Guide

## Requirements
* Knowledge of
    * ubuntu linux
    * git (managing your code)
    * python (backend code)
    * mysql (database)
    * php (website)

## Contest Architecture
### Website
The website communicates with the users. It accepts entries from the users, and returns them rankings. The website is also designed to offer them information about the current game, and to guide them through developing their bot.

### Manager
This is the central brain of the contest. It consists of a series of tasks that are run at regular intervals. It gets the entries submitted by the users through the website, compiles them, then sends them over to the workers. It then assigns workers to play games, the manager gets to pick maps and the players for each game. The set of results returned from the workers is processed using either [ELO](http://en.wikipedia.org/wiki/Elo_rating_system) or [Trueskill](http://en.wikipedia.org/wiki/Trueskill) to get rankings.

### Worker

## Contest Branches
There are multiple versions of the contest available.

### Epsilon
As of Mar 2011, the epsilon branch is the most stable one. The code was used for the Planet Wars competition, and later re-purposed for the Ants competition. The code is fairly inflexible though, only supporting type of game at a time.

### Zeta
Because epsilon was being so inflexible, new work has started on Zeta. The overall scope is to make the code modular and easy to use.
