

## *Problem statement*
Given an integer array (of length n), find and return all the subsets of input array.
NOTE- Subsets are of length varying from 0 to n, that contain elements of the array. But the order of elements should remain same as in the input array.  
**Note :**
```
The order of subsets are not important.
```
**Sample Input:**
```
3
15 20 12
```
**Sample Output:**
```
[] (this just represents an empty array, don't worry about the square brackets)
12 
20 
20 12 
15 
15 12 
15 20 
15 20 12 
```
## *Approach*
concept of backtracking
![[Pasted image 20250102195136.png]]
![[Pasted image 20250103213040.png]]

![[Pasted image 20250103212958.png]]

## *Code*

to only print the output: 
![[Pasted image 20250103151540.png]]
actual answer:
![[Pasted image 20250103184132.png]]