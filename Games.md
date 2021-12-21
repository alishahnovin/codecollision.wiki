Below is a list of the code / collision games, and the general idea behind how they work (strategies are not described below, only considerations)

# Soccer
 
Soccer is a 90-second simultaneous game: the game executes all strategies at once, for every player on the field. Once all strategies return their angle and power, the game runs until every object comes to a stop. The game executes each strategy once more. 

The winner is determined either by the first to 3 points, or whoever has the most goals scored after 90 seconds.

# Soccer SML
 
Soccer SML is built with the same principles of Soccer, with the addition that strategies can set the size of their players _(either small, medium or large.)_

Smaller players are faster, and can travel further but don't "hit" as hard.
Larger players are slower, and travel shorter distances but "hit" the hardest.

# Soccer Chess

Soccer Chess is built on the same principles of Soccer but is turn based: Each side has it's own turn. Strategies in Soccer will run in Soccer Chess, but they may not be the best strategic approach.

# Capture the Flag
 
Capture the Flag is a similar layout to Soccer, but rather than score goals the idea is to bounce the other player's 'flag' back into your own end-zone region.

# Sumo

Sumo is played on a circular 'field' where players try to knock each other out of the ring. It's a game of elimination - the last player to leave the ring wins.

# Floor is Lava
 
Played on a circular 'field' on each turn, a chunk of the field goes missing. If a player falls into a missing area, the team loses that player. It's a game of elimination: the winner is determined by who survives the longest.
