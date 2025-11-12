

## *Problem statement*
https://leetcode.com/problems/3sum/submissions/1810221731/
## *Approach*
https://takeuforward.org/data-structure/3-sum-find-triplets-that-add-up-to-a-zero/
## *Code*
```cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& arr) {
        vector<vector<int>>ans;
        sort(arr.begin(),arr.end());
        for(int i=0;i<arr.size();i++){
            //remove duplicates:
            if (i != 0 && arr[i] == arr[i - 1]) continue;
            int j=i+1,k=arr.size()-1;
            while(j<k){
                int sum = arr[i] + arr[j] + arr[k];
                if (sum < 0) {
                    j++;
                }
                else if (sum > 0) {
                    k--;
                }else{
                    vector<int>temp={arr[i],arr[j],arr[k]};
                    ans.push_back(temp);
                    j++;
                    k--;
                    //skip the duplicates:
                    while (j < k && arr[j] == arr[j - 1]) j++;
                    while (j < k && arr[k] == arr[k + 1]) k--;
                }
            }
        }
        return ans;
    }
};
```



