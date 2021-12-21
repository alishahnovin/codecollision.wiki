# Prerequisites

* You can run a tournament either virtually or in person.
* Determine one "MC" - who will host the event, share their screen, and is most familiar with the application controls (like how to set up tournaments, enable full-screen, etc.)
* Identify participants. Competitors should be comfortable with basic coding concepts - and while having experience with JavaScript is recommended, it's certainly not required.

In planning a tournament, one resource worth sharing is [documentation on the JavaScript Math class](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math). Anyone not familiar with JavaScript will need to know about this class to do anything from generating random values, measuring angles, etc.

# Participants & Teams

Any good tournament depends on the participants. It's up to you whether you have individuals compete, or if you form teams. If you're running with a team of mixed-abilities, it would be wise to ensure teams have at least 1 coder per team.

I wouldn't recommend having teams larger than 4 people - this can just get too chaotic.

# Selecting the Game

You should pick the game in advance of the tournament, and in advance of the prep time. Strategies do not apply universally - even across similar games.

# Prep Time

While all aspects of the code / collision tournament are up to you, I'd suggest giving a minimum of 45 minutes for teams to code their strategies. Depending on their skill level, less than 45 minutes will produce fairly basic strategies that make the tournament less exciting.

You can also give weeks of prep-time, and let team members coordinate on how/when they build their strategies.

Both methods will work well - some may prefer the additional prep-time to really test out their strategies.

# Structuring the Tournament

Establish your 'house rules' before hand. Some good basic are:
* If your code doesn't compile by the deadline, you're out.
* If your code crashes, you are eliminated.
* Do not share your strategy with other teams until _after_ the tournament (a fun side-activity is for spectators to try and 'reverse-engineer' strategies during the game.
* No Googling (for advanced teams)
* Must include some Math.random() for variability

# Round Robin or Brackets?

You may want to run the tournament differently depending on the number of teams. **code / collision runs games in a round-robin format**. This means teams will face every other team. The winner is determined by most games won.

The problem with a round-robin, however, is the number of matches involved. A round-robin with N participants will have has N x (N-1)/2 matches. To give a rough idea of the length of round-robin tournaments, refer to the table below:

<table>
<tr><td># Competitors</td><td># of Matches</td><td>Apx. Time Necessary</td></tr>
</table>
. 15 games can take almost 25 minutes. 