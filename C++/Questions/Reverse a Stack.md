

## *Problem statement*
You have been given two stacks that can store integers as the data. Out of the two given stacks, one is populated and the other one is empty. You are required to write a function that reverses the populated stack using the one which is empty.

**For Example:**

![Alt txt](https://files.codingninjas.in/reverse-of-a-stack-4732.png)
**Constraints:**
```
1 <= N <= 10^3
-2^31 <= data <= 2^31 - 1

Time Limit: 1sec 
```
**Sample Input 1:**
```
6
1 2 3 4 5 10
//Here, 10 is at the top of the stack.
```
**Sample Output 1:**
```
1 2 3 4 5 10
//Here, 1 is at the top of the stack.
```
## *Code*
![[Pasted image 20250123153140.png]]
## *Approach*
access the top element and add it to the extra stack and delete it from the input stack and repeat until the reversed stack is added to the extra stack and then do input = extra to copy the elements of the extra stack to the input stack.

