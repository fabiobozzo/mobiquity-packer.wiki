I had to read the "Packaging challenge" document before writing the first lines of code. 

At first glance, I smiled and told to myself: "great! that's the good old -knapsack problem- ... I know the solution!". 

'Knapsack' is a classic combinatorial optimization problem. Given a maximum capacity and a set of items, each having a numeric weight, your goal is to find the best option to maximize value while keeping the total weight of chosen items below (or equal) the max limit. 

Knapsack usually comes in different versions, the most common ones include: unbounded, bounded, 0-1, continuous and so on. In our case, it looks like we're facing the 0-1. In other words, we can pick (or not pick) every item just one time. 

The key point here is computational complexity. Anyone can manage to solve the problem by simply building ALL possible items combos, then loop over them, discarding impossible ones and sorting by value, to get the maximum one. 
However, that is the less efficient solution at all: as the number of items grows a little, the computation time increase enormously. 

Then I read again the assignment and noticed something tricky both in constraints and input sample. 
First of all, **weights have decimals**! My house of cards suddenly collapsed. 