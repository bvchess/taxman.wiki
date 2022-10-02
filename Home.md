![game 10 move 3](/bvchess/taxman/blob/master/img/10.3.png)

Taxman is a math game designed to teach students about factors and composites.  Here's an [introduction to the game](/bvchess/taxman/wiki/The-Game).  Playing the game with larger numbers is a computational challenge.  To get a feel for the approach used by this program, here's
[a walkthrough of the primary algorithm playing the game N=21](/bvchess/taxman/wiki/Walkthrough-for-N=21).

In roughly 70% of cases (including all games N < 20), an optimal solution for game N can be quickly derived from the optimal solution to game N-1.  [Details here](/bvchess/taxman/wiki/Reusing-a-previous-solution).
For games where an optimal solution is not as easy to find, the program searches for the maximum possible score.

The program speeds up the search process by decomposing the game into a series of [simpler
games](/bvchess/taxman/wiki/Taxman-Mini) (where a number is allowed to be a factor or a composite but not both). Optimal solutions to these simpler
games can be found in polynomial time. Finding an optimal solution to the over-all game involves finding an optimal
set of "promotions" that elevate a number from being used as tax in one game to being used as a move in the next game.  Identifying
an optimal set of promotions is a [bin packing problem](https://en.wikipedia.org/wiki/Bin_packing_problem).

A few important implications of this approach are:
1. The game is really about choosing the numbers the player will select, not about choosing the order of play.  Ordering the moves can be done quickly after the selections are made.
2. It isn't a computationally intensive problem to determine all of the numbers greater than N/2 that should be chosen.  The computationally intensive problem is choosing the subset of the optimal selections that are less than N/2.

Solutions to games n=1 to n=1000 are [here](https://raw.githubusercontent.com/bvchess/taxman/master/src/main/resources/optimal.json).