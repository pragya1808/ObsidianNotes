

## *Problem statement*
You have been given a queue that can store integers as the data. You are required to write a function that reverses the populated queue itself without using any other data structures.
![Alt txt](https://files.codingninjas.in/queue-1-4734.png)

![[Pasted image 20250123155826.png]]
## *Code*
```c++
// function Template for C++
#include<stack>
class Solution {
  public:
    queue<int> reverseQueue(queue<int> &q) {
        stack<int> s;
        while(!q.empty()){
            int f=q.front();
            s.push(f);
            q.pop();
        }        
        while(!s.empty()){
            int t=s.top();
            q.push(t);
            s.pop();
        }
        return q;
    }
};
```
![[Pasted image 20250123155851.png]]
## *Approach*

![[Pasted image 20250123155911.png]]
![[Pasted image 20250123155937.png]]
