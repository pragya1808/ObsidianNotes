

## *Problem statement*
https://leetcode.com/problems/majority-element/?envType=problem-list-v2&envId=divide-and-conquer
## *Approach*

## *Code*
```cpp
class Solution {
public:
    int majorityElement(vector<int>& nums) {
        int cnt=0,ele=0;
        for(int i=0;i<nums.size();i++){
            if(cnt==0){
                cnt=1;
                ele=nums[i];
            }else if(ele==nums[i]){
                cnt++;
            }else{
                cnt--;
            }
        }
        return ele;
    }
};
```
```c++
class Solution {
public:
    int countinrange(const vector<int>& a, int lo, int hi, int x) {
        int cnt = 0;
        for (int i = lo; i <= hi; i++) {
            if (a[i] == x) {
                cnt++;
            }
        }
        return cnt;
    }
    int majorityRec(const vector<int>& a, int lo, int hi) {
        // Base case: single element
        if (lo == hi) {
            return a[lo];
        }
        int mid = lo + (hi - lo) / 2;
        int left = majorityRec(a, lo, mid);
        int right = majorityRec(a, mid + 1, hi);
        // If both halves agree, return it
        if (left == right) return left;
        // Otherwise, count both in the current range
        int leftcount = countinrange(a, lo, hi, left);
        int rightcount = countinrange(a, lo, hi, right);
        return (leftcount > rightcount) ? left : right;
    }
    int majorityElement(vector<int>& nums) {
        return majorityRec(nums, 0, (int)nums.size() - 1);
    }
};

```

