![game 10 move 3](/bvchess/taxman/blob/master/img/10.3.png)

Here's an [introduction to the Taxman game](../The-Game).

To get a feel for the approach used by this program, here's [a walkthrough of the primary algorithm playing the game N=21](../Walkthrough-for-N=21).


In addition to the primary algorithm, I make use of the fact that, in many cases, the optimal solution to game N is closely related to the optimal solution for game N-1.  So before carrying out the algorithm, I look to see if the solution to N-1 can be reused.

