Look the following approach will bring up many many cases and you will have to choose many many threshold parameters.(Like what is the distance to the next cell with relation to current size for a successful split) If they are not perfect the result will not be good. In general this is why machine learning was invented. For an effective bot believe me you will need it.
Here is how I will go about it. (I can't read javascript so if this is already being done then one can delete this)

* Reinforcement learning is most successful in game paying (the best chess playing program is based on this)
* Among all Reinforcement learning algorithms "Q-learning" is most effective.
* Q-learning implemented with q-table is very simple, but requires discrete state-action space.
* good news is that the action space is already almost discrete. {movespeed[0,1], angle[0:10:360],split[0,1],feed[0,1]...}
* Bad news State space is not discrete. {position k-nearest cell and their size, position of boundary]
* Artificial discretization possible but makes the program extremely memory in efficient
* A neural network instead of Q-table solves all of the above.

It works like a charm. We did it on a simplified version of hill climb racing. I can code up the learning part in C++ but have no idea about javascript. If any one is willing to work with me we can talk. Ping me at parthaghosh.iitbbs@gmail.com


* ~~Add a session score that will show the biggest the bot has ever gotten before dying.~~ Done
* Add virus shooting when larger than 400.
* Avoid cells more than 5 times as big as the bot that have split nearby (to avoid players that split 4-5 times and feed themselves to a friend)
* Split when chasing a blob of less than half the bot's size
* Split over a group of lots of smaller blobs, even if the split is considered risky, as the resulting cell size after consuming them together is bigger than when considering each eaten blob alone
* Make the bot hide around viruses, if viruses are not a threat.