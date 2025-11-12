

## *Problem statement*
Given a generic tree, find and return the height of given tree. The height of a tree is defined as the longest distance from root node to any of the leaf node. Assume the height of a tree with a single node is 1.
**Constraints:**
```
Time Limit: 1 sec
```
**Sample Input 1:**
```
10 3 20 30 40 2 40 50 0 0 0 0 
```
**Sample Output 1:**
```
3
```
## *Code*
![[Pasted image 20250131115511.png]]
## *Approach*

recursively calling each child and diving deeper until we find the last leaf;
![[Pasted image 20250131121023.png]]![[Pasted image 20250201120751.png]]
