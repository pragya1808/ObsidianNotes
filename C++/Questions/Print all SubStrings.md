 

## Problem statement
For a given input string(str), write a function to print all the possible substrings.
**Substring**

```
A substring is a contiguous sequence of characters within a string. 
Example: "cod" is a substring of "coding". Whereas, "cdng" is not as the characters taken are not contiguous
```
##### Sample Input 1:

```
abc
```

##### Sample Output 1:

```
a 
ab 
abc 
b 
bc 
c 
```

## Approach
a
ab
abc -> start =i end increases by 1 after each iteration
b
bc
c
## Code

![[Pasted image 20241223141118.png]]

OR

![[Pasted image 20241223141236.png]]
