Below is a list of the code / collision games, and the general idea behind how they work (strategies are not described below, only considerations)

# General structure

The engine is designed to be symmetric, so you only need to write your strategy one way. Competitors won't know if they're going to be on the blue or red side, so angles are relative to their perspective: 0degrees is directly "in-front" and 180degrees is directly "behind." Additionally, since the games are symmetric along the x-axis, angles are expressed as +/- along the axis to simplify calculations.

<p align="center"> <img src="https://www.codecollision.dev/git-explanation.png" alt="code / collision explanation" /> </p>

For example: To check if a ball is "in-front" of you, within a certain range, you can write:

`if (Math.abs(ball.angle)<45) { ... }`

Which is simpler than:
`if ((ball.angle>=0 && ball.angle<45) || (ball.angle>315 && ball.angle<=360)) { ... }`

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
