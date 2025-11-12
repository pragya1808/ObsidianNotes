

## *Problem statement*
https://leetcode.com/problems/minimum-absolute-difference/description/
## *Approach*
![[Pasted image 20250613125816.png]]
![[Pasted image 20250613125746.png]]
## *Code*
```c++
#include<climits>

class Solution {

public:

vector<vector<int>> minimumAbsDifference(vector<int>& arr) {

vector<vector<int>>result;

int n=arr.size();

sort(arr.begin(),arr.end());

int mindiff=INT_MAX;

for(int i=0;i<n-1;i++){

if(abs(arr[i+1]-arr[i])<mindiff){

mindiff=abs(arr[i+1]-arr[i]);

}

}

for(int i=0;i<n-1;i++){

if(abs(arr[i+1]-arr[i])==mindiff){

result.push_back({arr[i],arr[i+1]});

}

}

return result;

}

};
```

