I had to read the "Packaging challenge" document before writing the first lines of code. 

At first glance, I smiled and told to myself: "great! that's the good old -**knapsack problem**- ... I know the solution!". 

'Knapsack' is a classic combinatorial optimization problem. Given a maximum capacity and a set of items, each having a numeric weight, your goal is to find the best option to maximize value while keeping the total weight of chosen items below (or equal) the max limit. 

Knapsack usually comes in different versions, the most common ones include: unbounded, bounded, 0-1, continuous and so on. In our case, it looks like we're facing the **0-1**. In other words, we can pick (or not pick) every item just one time. 

The key point here is **computational complexity**. 
Intuitive approach is kinda naive: you compute all the item combos not exceeding the box capacity. Then, you choose the one with higher value. The implementation of the algorithm use recursion. The idea is simple: for each item that you can take, see if it's better to take it or not. So there are only two possible path:
- you take the item, hence you remove it from your list and you decrease the capacity by the weight of the item;
- you don't take it, then you remove if from you list but you do not decrease the capacity;
Complexity is exponential. O(2^n)

If you print the recursion tree, you notice that the above function computes the same subproblems again and again.
The way to improve algorithm performance is **dynamic programming**.
Re-computations of same subproblems can be avoided by constructing a temporary bi-dimensional array in a bottom up manner.
Complexity is O(nW) where n is the number of items and W is the capacity of knapsack.

My plan is to show you both implementations and compare their performance. Easy peasy.

***

Then I read again the assignment and noticed something tricky both in constraints and input sample. 
First of all, **weights have decimals**! My house of cards suddenly collapsed. 
Having fractional weights transforms our problem into the "continuous" knapsack, which has to be solved using an heuristic approach (a greedy algorithm). 

I thought a lot about the domain (a 'package' filled by 'things' for my friend) and tried to be pragmatic. 
Although constraints section does not clarify that point, I assumed that weights would have at most two fractional digits, for simplicity. Anyway, that multiplies dynamic programming algorithm complexity X100 (because I have to convert weights to integers -without losing precision-).

In addition, constraints no.2 states "_There might be up to **15** items you need to choose from_".
That means recursive solution max complexity would be 2^15 = 32768. 
On the other hand, DP solution complexity for the first test case is 81*100*6 = 48600. 
Finally, I tried to come up with a solution which takes best from both. 

I chose to _not_ implement also the greedy algorithm, to keep my solution as simple as possible. 
However, the basic idea behind the greedy approach is to calculate the ratio value/weight for each item and sort the items on the basis of this ratio. Then take the item with the highest ratio and add next items until we can’t add the next item as a whole. The process does not guarantee that the output solution will be the optimal one.
Since the main processing time is spent on sorting, complexity is logarithmic. 