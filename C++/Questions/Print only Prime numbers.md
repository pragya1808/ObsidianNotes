

## Problem statement
Given an integer N, print all the prime numbers that lie in the range 2 to N (both inclusive).
Print the prime numbers in different lines.
## Approach

In the range (2,N) we apply first loop.
now, we apply second loop for (j=2,j<i);
in this range if i is not divisible by any number then it is a prime number;
## Code
![[Pasted image 20241222140232.png]]
here we use break in else statement to get out of the j look of flag turns false so as to print the right results;
