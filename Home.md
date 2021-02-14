Here's a high-level overview of my algorithm for finding optimal solutions to taxman games:
1. Represent the game as a graph
2. Divide the graph into a series of smaller games
3. Move numbers between the smaller games to find the highest possible score for the full game

On top of this algorithm I make use of the fact that, in many cases, the optimal solution to game N is closely related to the optimal solution for game N-1.  So before carrying out the algorithm, I look to see if the solution to N-1 can be reused.