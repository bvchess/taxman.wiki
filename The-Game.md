Here are the rules of the game:
* Create a pot of numbers from 1 to N.
*	Make a move by choosing a number from the pot, removing it from the pot, and adding it to your score. The tax man
     then claims all other factors of your number that are in the pot and adds these factors to his score. You may not
     take a number unless the tax man will get to take at least one factor (you must always pay tax!)
* Continue taking numbers and paying tax until you cannot claim any more numbers.
* The game ends with the tax man taking all remaining unclaimed numbers. You win if the sum of the numbers you have
  claimed is larger than the sum of the numbers taken by the tax man.

With N = 5, a game could go like this:
* The player takes 5, and the tax man gets 1.
* The player takes 4, and the tax man gets 2.
* The player can’t take any more numbers, so the tax man gets everything left in the pot, which in this case is one
  number: 3.
The final scores are:  
  - Player score: 5 + 4 = 9
  - Tax man score: 1 + 2 + 3 = 6
    
The player wins by 3.

The game caught my attention as an interesting optimization problem. How large a game can a computer play and get the 
best possible score? There are N factorial potential sequences of moves, so the search space is large.  This project
can play an optimal game (achieve the best possible score) for values of N up to 701.  Past that I run out of patience
and/or CPU time.