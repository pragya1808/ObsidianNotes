

## *Problem statement*
Given an array of length N, you need to find and return the sum of all elements of the array.
Do this recursively.

## *Approach*
we need to decrease the size of array with each recursion so that when n=0 return 0;
this will be be case
now in recursive case, when calling the function again , pass actual parameter as
arr+1 so that the index increases by 1 and size decreases by 1;
## *Code*
![[Pasted image 20241224210918.png]]
