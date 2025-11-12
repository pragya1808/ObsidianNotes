

## *Problem statement*

## *Approach*
https://chatgpt.com/share/6877b755-4ba4-8011-ac72-281c1b1edf0f
![[Pasted image 20250716191136.png]]
![[Pasted image 20250716195932.png]]
---

 Why not `!= 0`?

- The goal of the problem is to **combine all ropes into a single rope**.
- If you keep combining until the heap is **empty (size = 0)**, that means you would have _removed the last rope as well_ — but you actually want to **end with one final rope left** (the merged rope of all).

So the process must stop when **only 1 rope remains**. That rope represents the entire merged result.
## *Code*
```c++
#include<queue>
class Solution {
  public:
    int minCost(vector<int>& arr) {
        // code here
        priority_queue<int,vector<int>,greater<int>>minHeap;
        for(int i=0;i<arr.size();i++){
            minHeap.push(arr[i]);
        }
        int total=0;
        while(minHeap.size()!=1){
            int a=minHeap.top();
            minHeap.pop();
            int b=minHeap.top();
            minHeap.pop();
            total+=(a+b);
            minHeap.push(a+b);
        }
        return total;
    }
};
```


