

## *Problem statement*
For a given Binary Tree of type integer, print all the nodes without any siblings.
**Example Input :**
```
1 4 5 6 -1 -1 7 20 30 80 90 -1 -1 -1 -1 -1 -1 -1 -1
```
**Explanation:**
```
The input tree when represented in a two-dimensional plane, it would look like this:     
```
![[Pasted image 20250205180040.png]]
```
In respect to the root, node data in the left subtree that satisfy the condition of not having a sibling would be 6, taken in a top-down sequence. Similarly, for the right subtree, 7 is the node data without any sibling.

Since we print the siblings in the left-subtree first and then the siblings from the right subtree, taken in a top-down fashion, we print 6 7.
```
**Constraints:**
```
1 <= N <= 10^5
Where N is the total number of nodes in the binary tree.

Time Limit: 1 second
```
## *Code*
![[Pasted image 20250205180125.png]]
## *Approach*

