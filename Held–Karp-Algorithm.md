The Held-Karp algorithm is most famously used to solve the traveling salesman problem. The traveling salesman problem is a graph theory problem where there is a traveling salesman who wants to visit every city once starting from a particular city and ending back at that city. He wants to do this while minimizing his travel distance/time. This is best represented as a weighted undirected graph. Essentially we are finding all the different possible hamiltonian cycles and picking the best one or the one with the least distance. 

Before I delve into the Help-Karp algorithm, I want to touch base on the naive solution. Since we want to travel from our 
starting city to ALL the other cities at most once and then back, we should get a path like this : 
C0 --> {C1, C2, ... Cn-1} --> C0. 

![](https://github.com/puhtreeseeya/Playgrounds/blob/master/Assets/TSP-naive-diagram.png)


For a complete graph we can see the naive algorithm is quite inefficient because at the first level of the recursive call it is branching into n-1 cities and the next level branches to the remaining n-2 and so on and so forth making it an O(n!) algorithm. 

So let's say we have a complete graph of 4 vertices and let vertex A be our starting and ending vertex. 
Then we know our path has to be A --> {B, C, D} --> A.
 

<a href="url"><img src="https://github.com/puhtreeseeya/Playgrounds/blob/master/Assets/naive-vs-karp.jpg" align="left" height="500" width="300" ></a>

Let's look at our naive solution. We can see from a high level that when we branch from A->(B->D) and A->C->(B->D) we are essentially computing B->D twice. This means that our algorithm is inefficient. Because these calculations take place on different branches during our recursive calls, we don't have access to the answers. We are recomputing a lot of calculations that we may have already computed during previous recursive calls. 

The way Help-Karp algorithm proposes to solve this inefficiency is by flipping our recursive tree up-side down. For our complete graph we know that A must travel to all other vertices at most once and then return to A. This path can take the form of any permutation of the middle 3 vertices. Holding for A, there can be 3! different routes. I don't want to enumerate all of them but we know that the last vertex before returning to A can either be a 'B', 'C', or 'D'
(such as A->v1->v2->B->A, A->v1->v2->C->A, A->v1->v2->D->A). 

The algorithm works backwards so instead of recursing from one starting vertex we recurse from (n-1) second to last vertices. If we compare our naive and help-karp models we see that at places where we branch off into multiple recursive calls in our naive model, we are combining them in our help-karp model. 

Why do we do this? Well, let's look at the right most vertices at the last level of our naive tree (So we are looking at a 'C' with a number 2 underneth and a 'B' with 1 underneath). 

Naive says 
A --> D --> B --> C --> A OR A --> D --> C --> B --> A

Help-Karp says; 
Before returning to A we can return from B,C,D... but let's just look at B and C for now. 
If we chose the path A --> v1 --> v2 --> B --> A, then our v1 and v2 can either be D or C 
so {D,C} --> B. If we choose the path A --> V1 --> V2 --> C --> A, then our v1 and v2 can either 
be B or D so {B,D} --> C. 

Let's say we choose to return to B from C then our path takes the form of A --> v1 --> C --> B --> A. 
and let's say we choose to return to C from B so our path takes the form of A --> v1 --> B --> C --> A. 
So far we are traveling backwards with a path P1: A->B->C and P2: A->C->B and the only path left to calculate is from 
P1 is C->D and P2 is B->D. But wait a minute! Since A->B->C looks at the same vertices as A->C->B there's no reason to 
differentiate between the paths. Since our intention is to find the OPTIMAL path and since we have the distance from A->B->C and A->C->B we can just take the minimum of those two instead of having to recompute the values. 

That is the essential intuition behind the Help Karp Algorithm. Instead of recomputing subtrees like in our Naive solution, the Help Karp algorithm takes the minimum of previously computed paths and connects them whenever applicable resulting in a more efficient program. 







