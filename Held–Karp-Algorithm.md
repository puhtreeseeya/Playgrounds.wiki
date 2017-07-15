The Held-Karp algorithm is most famously used to solve the traveling salesman problem. The traveling salesman problem is a graph theory problem where there is a traveling salesman who wants to visit every city once starting from a particular city and ending back at that city. He wants to do this while minimizing his travel distance/time. This is best represented as a weighted undirected graph. Essentially we are finding all the different possible hamiltonian cycles and picking the best one or the one with the least distance. 

Before I delve into the Help-Karp algorithm, I want to touch base on the naive solution. Since we want to travel from our 
starting city to ALL the other cities at most once and then back essentially we should get a path like this : 
C0 --> {C1, C2, ... Cn-1} --> C0. We recurse on N-1 cities before returning to C0 and each recursive call returns the minimum distance from subsequent cities. 

![](https://github.com/puhtreeseeya/Playgrounds/blob/master/Assets/TSP-naive-diagram.png)

For a complete graph we can see the naive algorithm is quite inefficient we the first recursive call recursing on n-1 cities and the next on n-2 and so on and so forth making it an O(n!) algorithm. 


![](https://github.com/puhtreeseeya/Playgrounds/blob/master/Assets/K4-labeled.png)

So let's say we have a complete graph of 4 vertices and let vertex A be our starting and ending vertex. 
Then we know our path has to be A --> {B, C, D} --> A with each recursive call traveling to the our subset. 
 
A --> {B, C, D} --> A

First set of recursive calls 

A --> B --> {C, D} --> A

A --> C --> {B, D} --> A

A --> D --> {B, C} --> A

Second set of Recursive Calls

A --> B --> C --> {D} --> A
 
A --> B --> D --> {C} --> A 


A --> C --> B --> {D} --> A

A --> C --> D --> {B} --> A


A --> D --> B --> {C} --> A

A --> D --> C --> {B} --> A

Third Set of Recursive Calls: Theres another set of recursive calls that the program will make but it's kind of obvious and 
tedious to write it out. Can you figure out what they would be? 