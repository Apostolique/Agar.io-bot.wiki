###Escaping

Crude idea:
I believe the best way to handle escaping would be to have a variable hold the position of every enemies that it sees even if they get out of the visible screen. This allows for establishing explorable regions.

I believe a new cluster type should be created. One which would offer a compromise between eating food and running away. Based on enemy positions along side our own position, set down the new cluster type. With the right cluster value, the bot would decide to prioritize that new cluster instead of the food.

How those clusters are generated and where they will be placed still needs to be worked out.