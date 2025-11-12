

## *Problem statement*
https://leetcode.com/problems/find-lucky-integer-in-an-array/?envType=daily-question&envId=2025-07-05
## *Approach*

## *Code*
code 1:
```cpp
#include<climits>
class Solution {
public:
    int findLucky(vector<int>& arr) {
        unordered_map<int,int>map;
        for(int i=0;i<arr.size();i++){
            if(map.count(arr[i])){
                //or if map.find(arr[i])!=map.end()
                map[arr[i]]+=1;
            }else{
                map[arr[i]]=1;
            }
        }
        int maxfreq=-1;
        int lucky=-1;
        for(int i=0;i<arr.size();i++){
            if(map[arr[i]]==arr[i]){
                maxfreq=arr[i];
                lucky=max(lucky,maxfreq);
            }
        }
        return lucky;
    }
};
```
better code:
```cpp
class Solution {
public:
    int findLucky(vector<int>& arr) {
        int luckyInt =-1;
        sort(arr.begin(),arr.end());

        for(int i=1;i<arr.size();i++){
            int cnt = 1;
            while(i<arr.size() && arr[i]==arr[i-1]){
                cnt++;
                ++i;
            }
            if(cnt==arr[i-1]){
                luckyInt = arr[i-1];
            }
        }
        return luckyInt;
    }
};
```



