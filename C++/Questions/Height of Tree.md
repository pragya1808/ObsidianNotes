

## *Problem statement*
For a given Binary Tree of integers, find and return the height of the tree. Height is defined as the total number of nodes along the longest path from the root to any of the leaf node.
![[Pasted image 20250202162902.png]]
```
Height of the given tree is 3. 
```
![[Pasted image 20250202162935.png]]
## *Code*
![[Pasted image 20250202162945.png]]
## *Approach*
height increases by one for each node-level present and we have to check both left and right side to see which side has maximum levels. the side with maximum level will give the height.
