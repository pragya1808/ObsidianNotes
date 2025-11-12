

## *Problem statement*
https://leetcode.com/problems/number-of-laser-beams-in-a-bank/description/?envType=daily-question&envId=2025-10-27
## *Approach*

## *Code*
```cpp
class Solution {
public:
    int numberOfBeams(vector<string>& bank) {
        vector<int>arr(bank.size());
        for(int i=0;i<bank.size();i++){
            int freq=0;
            for(int j=0;j<bank[i].size();j++){
                if(bank[i][j]=='1'){
                    freq++;
                }
            }
            if(freq!=0){
                arr.push_back(freq);
            }
        }
        int res=0;
        for(int i=0;i<arr.size()-1;i++){
            res+=arr[i]*arr[i+1];
        }
        return res;
    }
};
```



