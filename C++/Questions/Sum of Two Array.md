

## Problem statement
Two random integer arrays/lists have been given as ARR1 and ARR2 of size N and M respectively. Both the arrays/lists contain numbers from 0 to 9(i.e. single digit integer is present at every index). The idea here is to represent each array/list as an integer in itself of digits N and M.

You need to find the sum of both the input arrays/list treating them as two integers and put the result in another array/list i.e. output array/list will also contain only single digit at every index.

**Note:**

```
The sizes N and M can be different. 

Output array/list(of all 0s) has been provided as a function argument. Its size will always be one more than the size of the bigger array/list. Place 0 at the 0th index if there is no carry. 

No need to print the elements of the output array/list.
Using the function "sumOfTwoArrays", write the solution to the problem and store the answer inside this output array/list. The main code will handle the printing of the output on its own.
```

## Approach
length of the output array will be max(n,m)+1 to accommodate the last carry over 
for eg if arrays are {9,2,3},{5,2,3} then the output array should have length of 4;

but if we take this length
cases like {2,3,4}, {2,3} the arr[0] will contain garbage value so we have to handle that case so in such case we will start printing from arr[1] element.

## Code
![[Pasted image 20241223130151.png]]

