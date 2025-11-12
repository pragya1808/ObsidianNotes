

## *Problem statement*
https://leetcode.com/problems/maximum-difference-between-increasing-elements/description/?envType=daily-question&envId=2025-06-16
## *Approach*
![[Pasted image 20250616161215.png]]
## *Code*
```c++
#include<climits>

class Solution {

public:

int maximumDifference(vector<int>& nums) {

int n=nums.size();

int minimum=nums[0];

int maxdiff=INT_MIN;

for(int j=1;j<n;j++){

if(nums[j]>minimum){

int diff =nums[j]-minimum;

if(diff>maxdiff){

maxdiff=diff;

}

}else{

minimum=nums[j];

}

}

if(maxdiff==INT_MIN){

return -1;

}

return maxdiff;

}

};
```


