

## *Problem statement*

You are given a 2D list (array) with dimensions N rows and M columns, filled with integers. Your task is to find the row or column that has the largest sum of its elements.

**Important Rules:**

```
- If two or more rows/columns have the same sum, choose the one that comes first.
- If a row and a column have the same largest sum, choose the row.
```

Goal: Return which row or column has the largest sum.

## *Approach*
initialise a variable max_sum= INT_MIN
find the sum of each row and if sum of row is greater than max sum out max_sum=row_sum
find each column sum and if any of it is greater than max_sum then give the column number of max col_sum
otherwise give the row number of max row_sum

## *Code*
![[Pasted image 20241223143026.png]]
