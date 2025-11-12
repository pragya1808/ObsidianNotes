

## *Problem statement*
Suppose you have a string, S, made up of only 'a's and 'b's. Write a recursive function that checks if the string was generated using the following rules:

```
a. The string begins with an 'a'
b. Each 'a' is followed by nothing or an 'a' or "bb"
c. Each "bb" is followed by nothing or an 'a'
```

If all the rules are followed by the given string, return true otherwise return false.
**Sample Input 1 :**

```
abb
```

**Sample Output 1 :**

```
true
```

**Sample Input 2 :**

```
abababa
```

**Sample Output 2 :**

```
false
```

**Explanation for Sample Input 2**

```
In the above example, a is not followed by either "a" or "bb", instead it's followed by "b" which results in false to be returned.
```
## *Approach*
for input like abbaaabbbb the output should return true,
so if the zeroth index is not equal to zero we return false;
we use a pointer index =0 initially if the index=a we keep increasing it by 1 recursively until we reach two consecutive 'bb' then we keep increasing index recusively by 2 until we reach a or end;
base case will be if the index reaches the end then it will return true if the index is not able to reach end it will return false;

## *Code*
![[Pasted image 20250102143327.png]]
