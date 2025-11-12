

## *Problem statement*
Given an array of length N and an integer x, you need to find and return the last index of integer x present in the array. Return -1 if it is not present in the array.

Last index means - if x is present multiple times in the array, return the index at which x comes last in the array.
You should start traversing your array from 0, not from (N - 1).

Do this recursively. _**Indexing in the array starts from 0.**_
## *Approach*
first understand the concept of finding first index then only you can understand this.
 - approach one- 
     if we stard indexing from last element then it will be easier to solve this question.
     ![[Pasted image 20241226193043.png]]
   - approach 2-
      if we start indexing fro zero, when we divid the array into 1 and n-1 part then we have to first check the n-1 part to return the last index and then the first element if the the value is not present in the n-1 elements.
## *Code*
- by approach 1:

![[Pasted image 20241226193846.png]]
- by approach 2:
 
![[Pasted image 20241226193916.png]]
