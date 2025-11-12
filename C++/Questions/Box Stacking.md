

## *Problem statement*
https://www.geeksforgeeks.org/problems/box-stacking/1
## *Approach*
### 🔹 Problem Restatement:
We have `n` boxes, each with `(h, w, l)`.
- We can **rotate boxes**, so any dimension can be the height, and the other two form the base `(length, width)`.
- We can use **multiple instances of the same box**.
- A box can be stacked **on top of another** if both its base dimensions are **strictly smaller** than the one below.
- Goal: **maximize total height** of the stack.
### 🔹 Key Observations:
[[Longest Increasing Subsequence]]
1. Each box `(h, w, l)` can generate **3 orientations**:
    - Height = `h`, base = `(max(w, l), min(w, l))`
    - Height = `w`, base = `(max(h, l), min(h, l))`
    - Height = `l`, base = `(max(h, w), min(h, w))`
    (We take `max, min` so width ≤ length, ensuring consistency in comparison.)
    
2. After generating all rotations, sort the boxes by **base area (length × width) in descending order**.  
    Why? → Larger base should come first when we try stacking.
    
3. Now it reduces to a **Longest Increasing Subsequence problem on 2D**:
    - We want the **tallest stack** such that for each pair `(i, j)`, box `i` can be placed on box `j`.
        
4. Use **Dynamic Programming**:
    - Let `dp[i]` = max stack height ending with box `i`.
    - Transition:
```cpp
    for (int j=0; j<i; j++) {
    if (len[j] > len[i] && wid[j] > wid[i]) {
        dp[i] = max(dp[i], dp[j] + height[i]);
    }
}
```
`Answer = max(dp[i])` over all boxes.
- ![[Pasted image 20250817233454.png]]
- 

## *Code*


```c++
class Solution {
  public:
    /*The function takes an array of heights, width and
    length as its 3 arguments where each index i value
    determines the height, width, length of the ith box.
    Here n is the total no of boxes.*/
    struct Box{
        int h,l,w;
    };
    int maxHeight(vector<int> &height, vector<int> &width, vector<int> &length) {
        // Your code here
        vector<Box>boxes;
        for(int i=0;i<height.size();i++){
            int h=height[i],l=length[i],w=width[i];
            boxes.push_back({h,max(l,w),min(l,w)});
            boxes.push_back({l,max(h,w),min(h,w)});
            boxes.push_back({w,max(l,h),min(l,h)});
        }
        sort(boxes.begin(),boxes.end(),[](Box&a, Box&b){
            return(a.l*a.w)>(b.l*b.w);
        });
        int m = boxes.size();
        vector<int> dp(m);
        for (int i=0; i<m; i++) dp[i] = boxes[i].h;
        for(int i=0;i<m;i++){
            for(int j=0;j<i;j++){
                if(boxes[j].l>boxes[i].l && boxes[j].w>boxes[i].w){
                    dp[i] = max(dp[i], dp[j] + boxes[i].h);
                }
            }
        }
        return *max_element(dp.begin(), dp.end());
    }
};
```
