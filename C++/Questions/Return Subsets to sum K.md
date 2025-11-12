

## *Problem statement*

Given an array A of size n and an integer K, return all subsets of A which sum to K.

**Subsets are of length varying from 0 to n, that contain elements of the array. But the order of elements should remain same as in the input array.**
## *Approach*
same approach as [[Return Subsets of an Array]]
except in the base case we only add the subset to the output array if the sum of all the elements of the subset == K;
## *Code*
![[Pasted image 20250104152254.png]]
![[Pasted image 20250104152308.png]]