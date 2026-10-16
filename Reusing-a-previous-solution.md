### Upper Bound
The upper bound for the optimal solution to game N, `opt(N)`, is no larger than `N + opt(N-1)`.  Since the largest value in game N is N itself, N can never be used to pay tax on some other selection because N is necessarily not a factor of any other number in the game (this is true for all numbers larger than N/2.)  If the optimal solution was any greater than `N + opt(N-1)` the player could ignore N and still score more than `opt(N-1)` which contradicts the definition of `opt(N-1)`.

### Reusing the previous solution
At the same time, `opt(N)` must be greater than `opt(N-1)`.  You can use an optimal solution to game N-1 to construct a higher scoring solution to game N as follows:

Play the selections in the solution to N-1 until the point at which N's last factor is about to be claimed by the taxman, then select N, then continue playing selections from the optimal solution to N-1 so long as each selection is legal (pays at least one factor as tax.)

This procedure might cause you to skip at most one selection from the solution to N-1, but since N is larger than any of the numbers in the game N-1, the score for this adapted solution is necessarily higher.  Note this solution may or may not be optimal for game N, but by showing that a larger solution exists, we know that the optimal solution for N must be at least this large.

### If we get lucky
If we apply the procedure above and achieve a score of `N + opt(N-1)` (meaning we didn't have to omit any selections from the solution to N-1) then we know no higher score is possible, and we've therefore constructed an optimal solution for game N.

### If N is prime
If N is prime, then the procedure above will take N as the first move (paying 1 as tax) and therefore omit what was previously the highest prime, `p`.  It's reasonably easy to see this will result in an optimal solution for game N even though it does not achieve a score of `N + opt(N-1)` instead achieving `N + opt(N-1) - p`.

The same idea also makes N = 2p easy for any prime p. Since p can only be selected as a first move, and the solution to N-1 opens with a larger prime (there is always one between p and 2p), so p is still in the pot at the end: N can be selected last and we get lucky with a score of N + opt(N-1).

### Half are easy

I was surprised to find that this set of techniques allows me to find a provably optimal solution to N based on an optimal solution to N-1 in almost half of the games between 2 and 2175 (the range I evaluated).