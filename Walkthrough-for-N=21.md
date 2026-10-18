This page illustrates the algorithm at work finding an optimal solution for the game N=21.  The numbers that will eventually be selected as part of the solution are shown with a heavier ring around them.

### Step 1
Create a graph of [maximal factors](/bvchess/taxman/wiki/Definitions#maximal-factor).  I like to visualize these graphs with the nodes in ranks according to the number of factors each has.

<img src="/bvchess/taxman/blob/master/web/img/n%3D21%20step%201%20make%20graph.png" width=600px/>



### Step 2
Associate numbers with no composites in the game (source nodes in the graph) with their maximal factors.  I call these _frames_.  Note that all source nodes are among the upper half of the numbers, so they're the numbers we most want to select.

<img src="/bvchess/taxman/blob/master/web/img/n%3D21%20step%202%20making%20frames.png" width=600px/>



### Step 3
Think of the frames as an ordered set of simpler but interdependent games.  (I call this simpler game [Taxman Mini](/bvchess/taxman/wiki/Taxman-Mini).)

<img src="/bvchess/taxman/blob/master/web/img/n%3D21%20step%203%20frames.png" width=650px/>



### Step 4
Eliminate source nodes that should not be selected within each frame.  (A frame with more sources than factors is a sure indication that one or more sources must be eliminated.)  In this game the numbers 11, 13, and 17 are eliminated from frame A because they share their only factor with 19, and therefore only one of the four can be selected.  For this game the elimination step is equivalent to the well-known "take the highest prime" strategy, but for other games non-prime numbers are also sometimes eliminated. When this step is finished, all remaining source nodes within a frame can be selected (provided they are selected in the right order.)

<img src="/bvchess/taxman/blob/master/web/img/n%3D21%20step%204%20eliminate%20impossible.png" width=650px/>



### Step 5
Until it’s time to produce a full solution, ignore frames that have exactly as many factors as they need for all source nodes to be selected.  I call a frame _closed_ if it has exactly the right number of factors.  At this point frames A and D are closed.

<img src="/bvchess/taxman/blob/master/web/img/n%3D21%20step%205%20ignore%20closed.png" width=650px/>



### Step 6
Find an optimal set of factors to promote into being sources in the next frame forward.  In order to be promoted, the
donating frame must be able to use all of its sources as selections without using the promoted factor as tax, and the receiving frame must be able to use all of its sources as selections and also use the newly promoted source as a selection.

In this game frame C can give up any single one of its factors, but 9 is the best possible promotion because B cannot accept 10 and still select all of its sources.  After promoting 9, all frames are closed.

I don't know of a computationally efficient way to select the optimal set of promotions.  This isn't an issue for this example, but it's this step that eventually limits the maximum size of the game this approach can handle.

<img src="/bvchess/taxman/blob/master/web/img/n%3D21%20step%206%20find%20promotions.png" width=300px/>


### Step 7
Create a complete solution by solving each frame in order from front (A) to back (D).

<img src="/bvchess/taxman/blob/master/web/img/n%3D21%20step%207%20solve%20in%20order.png" width=600px/>

Frame solutions:  
A: 19  
B: 9, 15, 21, 14  
C: 18, 12, 20  
D: 16

Complete solution: 19, 9, 15, 21, 14, 18, 12, 20, 16
