

## *Problem statement*

For a given two strings, 'str1' and 'str2', check whether they are a permutation of each other or not.

**Permutations of each other**

```
Two strings are said to be a permutation of each other when either of the string's characters can be rearranged so that it becomes identical to the other one.

Example: 
str1= "sinrtg" 
str2 = "string"

The character of the first string(str1) can be rearranged to form str2 and hence we can say that the given strings are a permutation of each other.
```

## *Approach*

If the frequency of each character in the two strings is equal then the two strings will be permutations of each other;
so, if we sort the two strings then the 2 sorted strings must be equal to each other for the original strings to be permutations of each other;
## *Code*

![[Pasted image 20241223222534.png]]

