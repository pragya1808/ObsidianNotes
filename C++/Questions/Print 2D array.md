

## *Problem statement*
Given a 2D integer array with n rows and m columns. Print the 0th row from input n times, 1st row n-1 times…..(n-1)th row will be printed 1 time.

Detailed explanation ( Input/output format, Notes, Images )

##### Sample Input 1:

```
3 3
1 2 3
4 5 6
7 8 9
```

##### Sample Output 1 :

```
1 2 3
1 2 3
1 2 3
4 5 6
4 5 6
7 8 9
```

## *Approach*

0th row is printed n times
1th row is printed n-1 times
2th row is printed n-2 times ... and so on
so i-th row is printed n-i times
## *Code*

![[Pasted image 20241223234918.png]]

