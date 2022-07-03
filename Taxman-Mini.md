Taxman Mini is a simplified version of the taxman game that has the advantage that an optimal solution can be found in polynomial time.  Taxman Mini has all the same rules as the regular Taxman game, but there is an additional constraint on the set of numbers you can use to play.  Here are three ways to state the constraint:
1. The game must be played with a set of numbers that are prime relative to one another and a set of numbers that have the relative primes as factors.  No composite in the game can have any factor in the game other than the relative primes.
2. In the maximal factor graph for the game, a vertex is allowed to have incoming edges or outgoing edges, but not both.
3. The maximum depth of the maximal factor graph is 2 (making the maximal factor graph bipartite.) 

With this constraint in mind, here's a recursive procedure that will output a sequence of selections that achieve an optimal score for a game of Taxman Mini under the further assumption that all potential selections can in fact be selected by the player.  If not all can be selected, the procedure raises an error.

    solve_mini(C: a set of potential selections, F: a set of maximal factors):
        if C is empty:
            return an empty sequence
        else if C contains a number c that has only a single factor f in F:
            return c followed by solve_mini(C without c, F without f)
        else if F contains a number f that is a maximal factor of only one number c in C:
            return solve_mini(C without c, F without f) followed by c
        else:
            ERROR: cannot select all members of C using F

But how can we know if all potential selections can in fact be selected?  Here's a procedure that returns the optimal subset of selections from a set of potential selections by greedily taking selections from largest to smallest:

    optimize_mini(C: a set of potential selections, F: a set of maximal factors):
    
        let optC be an empty set
        let rF be an empty set
    
        for c in C in descending order:
            let rF2 be the union of rF and all maximal factors of c in F
            let optC2 be the union of optC and {c}
            if solve_mini(optC2, rF2) does not raise an error:
                let optC be optC2
                let rF be rF2

        return optC

If you walk through `optimize_mini({2,3,5,7}, {1})` you'll see it returns `{7}`.  One way to view `optimize_mini` is as a generalization of the "take the highest prime" strategy.