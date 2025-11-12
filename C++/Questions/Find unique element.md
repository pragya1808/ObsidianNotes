

## Problem statement
You have been given an integer array/list(ARR) of size N. Where N is equal to [2M + 1].

Now, in the given array/list, 'M' numbers are present twice and one number is present only once.

You need to find and return that number which is unique in the array/list.

 **Note:**

```
Unique element is always present in the array/list according to the given condition.
```

## Approach

To solve the problem of finding the unique element in the array where every other element appears twice, we can use the **XOR operator**. The XOR operation has the following properties:

1. a⊕a=0a \oplus a = 0a⊕a=0 (any number XORed with itself is 0).
2. a⊕0=aa \oplus 0 = aa⊕0=a (any number XORed with 0 remains unchanged).
3. XOR is commutative and associative, meaning the order of operations does not matter.

Thus, if we XOR all the elements in the array, the duplicate elements will cancel out, leaving only the unique number.

## Code
```cpp
class Solution {
public:
    int singleNumber(vector<int>& nums) {
        int unique=0;
        for(int i=0;i<nums.size();i++){
            unique^=nums[i];
        }
        return unique;
    }
};
```
