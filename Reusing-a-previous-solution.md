### Upper Bound
The upper bound for the optimal solution to game N, `opt(N)`, is no larger than `N + opt(N-1)`.  Since the largest value in game N is N itself, N can never be used to pay tax on some other selection because N is necessarily not a factor of any other number in the game.  If the optimal solution was any greater than `N + opt(N-1)` the player could ignore N and still score more than `opt(N-1)` which contradicts the definition of `opt(N-1)`.

### Reusing the previous solution
The optimal solution to game N, `opt(N)`, is greater than `opt(N-1)`.  You can use an optimal solution to game N-1 to construct a potentially optimal solution to game N by inserting N into the optimal solution to game N-1 as follows:

Play the selections in the solution to N-1 until the point at which N's last factor is about to be claimed by the taxman, then select N, then continue playing selections from the optimal solution to N-1 so long as each selection is legal (pays at least one factor as tax.)

This procedure might cause you to skip at most one selection from the solution to N-1, but since N is larger than any of the numbers in the game N-1, the score for this adapted solution is necessarily higher.  Note this solution may or may not be optimal for game N, but by showing that a larger solution exists, we know that the optimal solution for N must be at least this large.

### If we get lucky
If we apply the procedure above and achieve a score of `N + opt(N-1)` (meaning we didn't have to omit any selections from the solution to N-1) then we know no higher score is possible, and we've therefore constructed an optimal solution for game N.

### If N is prime
If N is prime, then the procedure above will take N as the first move (paying 1 as tax) and therefore omit what was previously the highest prime, `p`.  It's reasonably easy to see this will result in an optimal solution for game N even though it does not achieve a score of `N + opt(N-1)` instead achieving `N + opt(N-1) - p`.

### Generalizing
More generally, if selecting N means there is no better alternative than omitting a selection `x` from the optimal solution to N-1, then if the procedure above results in a score of `N + opt(N-1) - x`, then we know this solution is optimal.

I was surprised to find that this set of techniques allows me to find an optimal solution to N based on an optimal solution to N-1 in roughly 70% of the games between 1 and 1000.