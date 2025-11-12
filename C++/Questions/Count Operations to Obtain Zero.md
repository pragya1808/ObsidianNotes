

## *Problem statement*
https://leetcode.com/problems/count-operations-to-obtain-zero/?envType=daily-question&envId=2025-11-09

## *Code*
brute force:
```cpp
class Solution {
public:
    int countOperations(int num1, int num2) {
        int op = 0;
        while (num1 != 0 && num2 != 0) {
            if (num1 >= num2)
                num1 -= num2;
            else
                num2 -= num1;
            op++;
        }
        return op;
    }
};
```
In the brute force way (your earlier code), we literally perform the subtraction one by one:
This can take many iterations — especially if one number is much larger.
### ⚡ Optimized idea
Notice that:
> Subtracting the smaller number repeatedly from the larger number  
> is the same as taking the **integer division**.

Example:  
If `a = 10` and `b = 3`  
then instead of:
```cpp
10- 3 = 7   (1) 
7 - 3 = 4    (2) 
4 - 3 = 1    (3)`
```
We can just do it in one step:
```cpp
10 / 3 = 3  → there were 3 subtractions
10 % 3 = 1  → remainder becomes new value
```

**Optimised Code**
```cpp
class Solution {
public:
    int countOperations(int num1, int num2) {
        int cnt = 0, a = max(num1, num2), b = min(num1, num2);
        while (a && b) {
            cnt += a / b;
            a %= b;
            swap(a, b);
        }
        return cnt;
    }
};
```
 
 **🧩 Step-by-step explanation of your code**
```cpp
int countOperations(int num1, int num2) {
    int cnt = 0, a = max(num1, num2), b = min(num1, num2);
```
- `a` is the larger number
- `b` is the smaller one
- `cnt` will store the total number of subtractions performed (operations count)
```cpp
while (a && b) {
```
Continue as long as **both numbers are non-zero**.  
When either becomes 0, we stop.
```cpp
cnt += a / b;
```
- This line adds how many times `b` can be subtracted from `a`.  
    (That’s the integer quotient of `a / b`.)
For example, if `a=10, b=3`,  
`a / b = 3` → we’ve effectively done 3 subtraction operations.
```cpp
a %= b;
```
- After performing all those subtractions, `a` becomes the **remainder** (`a % b`),  
which is the leftover part after removing multiples of `b`.
```cpp
swap(a, b);
```
- Now we switch roles.  
The smaller number (`b`) becomes the new larger number, and the remainder (`a`) becomes the smaller one.  
This is necessary because next step we again need `a` to be the bigger number.
```cpp
return cnt;

```