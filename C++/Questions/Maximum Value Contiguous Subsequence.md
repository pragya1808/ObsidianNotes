
Given an [array](https://www.geeksforgeeks.org/dsa/array-data-structure-guide/) **arr[]** of size **N**, the task is to find the maximum sum [non-empty subsequence](https://www.geeksforgeeks.org/dsa/generating-all-possible-subsequences-using-recursion/) present in the given array.



If there are no negative numbers, then the solution is just the sum of all elements in the
given array. If negative numbers are there, then our aim is to maximize the sum there can be a negative number in the contiguous sum.

Brute Force:
![[Pasted image 20250815233346.png]]

Improved Complexity:
if we have already calculated the sum for the subsequence i,...,j – 1, then we need only one more addition to get the sum for the subsequence i,...,j.
![[Pasted image 20250815233506.png]]
![[Pasted image 20250815233533.png]]
![[Pasted image 20250815233559.png]]

