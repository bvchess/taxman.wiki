Taxman Mini is a simplified version of the taxman game that has the advantage that an optimal solution can be found in polynomial time.  Taxman Mini has all the same rules as the regular Taxman game, but there is a constraint on the set of numbers you can use to play.  Here are four ways to state the constraint:
1. Composites comprised of other composites are not allowed.
1. The game must be played with a set of numbers that are prime relative to one another and a set of numbers that are composites that have the relative primes as maximal factors.
2. In the maximal factor graph, a vertex is allowed to have incoming edges or outgoing edges, but not both.
3. The maximum depth of the maximal factor graph is 2. 

With this constraint in mind, here's a recursive algorithm that will achieve an optimal score for a game of Taxman Mini under the further assumption that all composites can be selected by the player:

    solve_mini(C: a set of composites, F: a set of factors):
        if C is empty:
            return an empty sequence
        if C contains a number c that has only a single factor f in F:
            return c followed by solve_mini(C without c, F without f)
        if F contains a number f that has only a single composite c in C:
            return solve_mini(C without c, F without f) followed by c