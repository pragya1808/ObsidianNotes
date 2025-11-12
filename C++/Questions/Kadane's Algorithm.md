

## *Problem statement*
You are given an integer array **arr[].** You need to find the **maximum** sum of a subarray (containing at least one element) in the array **arr[]**.
**Note :** A ****subarray**** is a continuous part of an array.

https://www.geeksforgeeks.org/problems/kadanes-algorithm-1587115620/1
## *Approach*
The idea of [****Kadane's algorithm****](https://www.geeksforgeeks.org/problems/kadanes-algorithm-1587115620/1) is to traverse over the array from left to right and for each element, find the maximum sum among ****all subarrays ending at that element****. The result will be the maximum of all these values.

To calculate the maximum sum of subarray ending at current element, say ****maxEnding****, we can use the maximum sum ending at the previous element.

So for any element, we have two choices:

> ****Choice 1:**** Extend the maximum sum subarray ending at the previous element by adding the current element to it. If the maximum subarray sum ending at the previous index is ****positive****, then it is always better to extend the subarray.
> 
> ****Choice 2:**** Start a new subarray starting from the current element. If the maximum subarray sum ending at the previous index is ****negative****, it is always better to start a new subarray from the current element.

This means that **maxEnding at index i = max(maxEnding at index (i - 1) + arr[i], arr[i])*** and the ***maximum** value of maxEnding at any index will be our answer.
## Code*
