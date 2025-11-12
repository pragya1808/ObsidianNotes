

## *Problem statement*

## *Approach*
- Create a variable maxPro and store 0 initially.
- Create a variable minPrice and store some larger value(ex: MAX_VALUE) value initially.
- Run a for loop from 0 to n.
- Update the minPrice if it is greater than the current element of the array
- Take the difference of the minPrice with the current element of the array and compare and maintain it in maxPro.
- Return the maxPro.

🔹 DP Idea (State Definition)
- We can **either skip** (same profit as before): `dp[i-1]`
- Or **sell today** (profit = `prices[i] - min_price_so_far`)
![[Pasted image 20251023173720.png]]
![[Pasted image 20251023173741.png]]

## *Code*
```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int maxpro=0;
        int minpri=INT_MAX;
        for(int i=0;i<prices.size();i++){
            minpri = min(minpri, prices[i]);
            maxpro = max(maxpro, prices[i] - minpri);
        }
        return maxpro;
    }
};
```



