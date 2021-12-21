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

## Round Robin
You may want to run the tournament differently depending on the number of teams. **code / collision runs games in a round-robin format**. This means teams will face every other team. The winner is determined by most games won.

The problem with a round-robin, however, is the number of matches involved. A round-robin with N participants will have has N x (N-1)/2 matches. To give a rough idea of the length of round-robin tournaments, refer to the table below:

<table>
<tr><td># Competitors</td><td># of Matches</td><td>Apx. Duration</td></tr>
<tr><td>2</td><td>1</td><td>2mins</td></tr>
<tr><td>3</td><td>3</td><td>5mins</td></tr>
<tr><td>4</td><td>6</td><td>10mins</td></tr>
<tr><td>5</td><td>10</td><td>15mins</td></tr>
<tr><td>6</td><td>15</td><td>30mins</td></tr>
<tr><td>7</td><td>21</td><td>45mins</td></tr>
<tr><td>8</td><td>28</td><td>45mins</td></tr>
<tr><td>9</td><td>36</td><td>1hr</td></tr>
<tr><td>10</td><td>45</td><td>1.5hrs</td></tr>
<tr><td>11</td><td>55</td><td>1.5hrs</td></tr>
<tr><td>12</td><td>66</td><td>2hrs</td></tr>
<tr><td>13</td><td>78</td><td>2hrs</td></tr>
<tr><td>14</td><td>91</td><td>2.5hrs</td></tr>
<tr><td>15</td><td>105</td><td>3hrs</td></tr>
</table>

For higher-number teams, you may want to consider alternative set-ups.

## Round-Robin Pools

If you have a larger number of participants, you can may want to consider breaking teams up into sub-groups or pools. For example, forming pools of 3-4 gets you:

<table>
<tr><td># Competitors</td><td># of Pools</td><td>Apx. Duration</td></tr>
<tr><td>10</td><td>4</td><td>25mins</td></tr>
<tr><td>11</td><td>4</td><td>25mins</td></tr>
<tr><td>12</td><td>4</td><td>30mins</td></tr>
<tr><td>13</td><td>5</td><td>35mins</td></tr>
<tr><td>14</td><td>5</td><td>35mins</td></tr>
<tr><td>15</td><td>5</td><td>40mins</td></tr>
</table>

While code / collision won't do this for you out of the box _(yet!)_ you can easily manage this by pre-defining your groups and loading/running them accordingly.

## Single or Double-Elimination

If you want to run an elimination tournament (1 loss, or 2 losses and a team is eliminated) you will need to run code / collision manually. You'll want to set up a tournament bracket (on a whiteboard, for example) to track match-ups, and then select the 2 teams that go head-to-head to determine who advances and who is eliminated.

While code / collision won't do this for you out of the box _(yet!)_ you can easily manage this by pre-defining your groups and loading/running them accordingly.