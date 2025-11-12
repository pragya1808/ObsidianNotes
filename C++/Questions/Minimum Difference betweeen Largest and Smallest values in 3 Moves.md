

## *Problem statement*
https://leetcode.com/problems/minimum-difference-between-largest-and-smallest-value-in-three-moves/
## *Approach*
![[Pasted image 20250613151202.png]]
![[Pasted image 20250613151211.png]]

## *Code*
```c++
int minDifference(vector<int>& nums) {
    int n = nums.size();
    if (n <= 4) return 0;

    sort(nums.begin(), nums.end());

    int option1 = nums[n - 4] - nums[0];     // remove 3 largest
    int option2 = nums[n - 1] - nums[3];     // remove 3 smallest
    int option3 = nums[n - 2] - nums[2];     // remove 2 smallest + 1 largest
    int option4 = nums[n - 3] - nums[1];     // remove 1 smallest + 2 largest

    return min({option1, option2, option3, option4});
}

```


