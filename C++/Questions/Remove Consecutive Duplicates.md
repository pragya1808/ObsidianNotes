

## *Problem statement*
For a given string(str), remove all the consecutive duplicate characters.

**Example:**

```
Input String: "aaaa"
Expected Output: "a"

Input String: "aabbbcc"
Expected Output: "abc"
```

######  Input Format:

```
The first and only line of input contains a string without any leading and trailing spaces. All the characters in the string would be in lower case.
```

**Output Format:**

```
The only line of output prints the updated string.
```

## *Approach*

iterate s for loop through the loop where if the element is equal to the previous element then put the previous element= ' ';
now use the push zeroes concept to push the spaces towards end;

## *Code*

![[Pasted image 20241223223435.png]]

