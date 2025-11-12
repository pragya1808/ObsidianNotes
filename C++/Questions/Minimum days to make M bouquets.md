

## *Problem statement*
https://leetcode.com/problems/minimum-number-of-days-to-make-m-bouquets/
## *Approach*
We can’t directly simulate every day — that’s too slow.  
Instead, we use **binary search** on the number of days:

- Minimum day = `min(bloomDay)`
- Maximum day = `max(bloomDay)`
- For a given day `mid`, we check:  
    👉 _Can we make at least `m` bouquets if we wait `mid` days?_
If yes → try to do it in fewer days (`high = mid - 1`)  
If no → we need more days (`low = mid + 1`)
## *Code*
```cpp
class Solution {
public:
    int canmake(vector<int>&bloomday, int m, int k, int day){
        int bouquet=0,flower=0;
        for(int i=0;i<bloomday.size();i++){
            if(bloomday[i]<=day){
                flower++;
                if(flower==k){
                    bouquet+=1;
                    flower=0;
                }
            }else{
                flower=0;
            }
        }
        return bouquet>=m;
    }
    int minDays(vector<int>& bloomday, int m, int k) {
        long long total= 1LL*m*k;
        if(total>bloomday.size()){
            return -1;
        }
        int low = *min_element(bloomday.begin(), bloomday.end());
        int high = *max_element(bloomday.begin(), bloomday.end());
        int ans = -1;
        while(low<=high){
            int mid=low+(high-low)/2;
            if(canmake(bloomday,m,k,mid)){
                ans=mid;
                high=mid-1;
            }else{
                low=mid+1;
            }
        }
        return ans;
    }
};
```


