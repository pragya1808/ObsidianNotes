

## *Problem statement*
https://leetcode.com/problems/minimum-time-to-make-rope-colorful/?envType=daily-question&envId=2025-11-04
## *Approach*
https://chatgpt.com/share/690a3b4d-6a28-8011-aac2-d6d4bdadb214
Each balloon has a `neededTime[i]` (the time to remove it).  
If we have to remove some balloons, we want to do it **in the least total time** possible.

So for `"aaa"` with `neededTime = [3, 5, 10]`:
- You must keep **1 balloon** (any one, doesn’t matter which color—they’re all ‘a’).
- You must **remove the others** (to make them not adjacent).
Which one should you keep?  
→ The one that takes the **most time to remove**, because keeping it saves the most cost.
![[Pasted image 20251104231545.png]]
## *Code*
```cpp
class Solution {
public:
    int minCost(string colors, vector<int>& neededTime) {
        int total = 0;
        int maxTime = neededTime[0];

        for (int i = 1; i < colors.size(); i++) {
            if (colors[i] == colors[i - 1]) {
                total += min(maxTime, neededTime[i]);
                maxTime = max(maxTime, neededTime[i]);
            } else {
                maxTime = neededTime[i];
            }
        }

        return total;
    }
};
```


