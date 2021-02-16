![game 10 move 3](/bvchess/taxman/blob/master/img/10.3.png)

Taxman is a math game designed to teach students about factors and composites.  Here's an [introduction to the game](/bvchess/taxman/wiki/The-Game).  Playing the game with larger numbers is a computational challenge.  To get a feel for the approach used by this program, here's
[a walkthrough of the primary algorithm playing the game N=21](/bvchess/taxman/wiki/Walkthrough-for-N=21).

In about 70% of cases, an optimal solution for game N can be quickly derived from the optimal solution to game N-1.
For games where an optimal solution is not as easy to find, the program takes advantage of the fact that the maximum
feasible score for game N is no more than N larger than the optimal score for game N-1.  The program tries to find a
solution totaling the maximum feasible score and, if none can be found, targets a score one less than that.  It
proceeds downward until a solution can be found.

The program speeds up the search process for each potential solution total by decomposing the game into a series of simpler
games (where a number is allowed to be a factor or a composite but not both). Optimal solutions to these simpler
games can be found in polynomial time. Finding an optimal solution to the over-all game involves finding an optimal
set of "promotions" that elevate a number from being used as tax in one game to being used as a move in the next game.  Identifying
an optimal set of promotions is a [bin packing problem](https://en.wikipedia.org/wiki/Bin_packing_problem).