

## *Problem statement*
You have been given a singly linked list of integers. Write a function to print the list in a reverse order.
To explain it further, you need to start printing the data from the tail and move towards the head of the list, printing the head data at the end.
```
You can’t change any of the pointers in the linked list, just print the linked list in the reverse order.
```
**Constraints :**
```
1 <= t <= 10^2
0 <= M <= 10^3
```
## *Code*
![[Pasted image 20250118213534.png]]
## *Approach*
we first call recursion for all elements except the first element so that output can be printed first and then do calculation for first element
