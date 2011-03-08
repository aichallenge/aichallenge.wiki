You are here because you want to help improve the contest for the benefit of all. This is a Noble quest, and your efforts are fully encouraged. Here are a few tips and rules, to help keep things from descending into chaos. Please follow them religiously.

# For People Who Are New to the Project

You are probably a participant in the AI Challenge. You have some coding experience, and you want to help make the contest better. But you don't know any contest administrators, committers, or contributors. You're not quite sure how to get "in" to the project so that you can start contributing code. This section is for you. Here is how to get "in".

* Join the [IRC channel](irc://irc.freenode.net/#aichallenge). This is where you will find other contestants, committers, and admins hanging out
    * You can either use the [webchat](http://webchat.freenode.net/?channels=aichallenge&uio=d4) for this.
    * Or download an IRC client and connect it to irc.freenode.net, then join the room #aichallenge.
* Read the ai-contest project Wiki. You don't have to read it all. Just the stuff that you're curious about. Nothing formal.
* Get familiar with the code by browsing through it.
* File an [issue](https://github.com/aichallenge/aichallenge/issues). If you find a problem with the contest or you have an idea to make it better, [file an issue](https://github.com/aichallenge/aichallenge/issues). You will get a lot more attention if you submit a pull request and actually provide the fix. Consult with people in the IRC channel as you go.
6. Fix someone else's [issue](https://github.com/aichallenge/aichallenge/issues). If you see an issue that has no fix, and you think you know how to fix it, give it a try. Fork the code and send a pull request. People will love you if you do this.

# For Contributors

You want to contribute code to the contest, but you do not have committer access to the code repository.

* Fork/clone the repository
* Make changes
* Test your changes
* Send a pull request
* You do not need to update your form with new changes from upstream unless there have been changes in the same region. If you do need to do this, use `git pull` to pull upstream instead of the Fork Queue feature from github.

# For Commiters
* ***Use branches*** with liberty. New feature => new branch.
    * At the same time, delete branches that are not needed anymore
* Remember that zeta/epsilon branch will always be the live ones, make sure they're stable when used.
* Pull often, in order to minimize simple merges, they kinda pollute the tree. Ideally pull before you start working.