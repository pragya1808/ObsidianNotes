

## *Problem statement*
https://leetcode.com/problems/implement-queue-using-stacks/submissions/1673616877/
## *Approach*
![[Pasted image 20250623160859.png]]
## *Code*
```cpp
#include<stack>
class MyQueue {
public:
    stack<int>s1;
    stack<int>s2;
    MyQueue() {
        
    }
    
    void push(int x) {
        s1.push(x);
    }
    
    int pop() {
        int f;
        if(!s2.empty()){
            f=s2.top();
          s2.pop();
        }else{
            while(!s1.empty()){
            int t=s1.top();
            s2.push(t);
            s1.pop();
            }
            f=s2.top();
            s2.pop();
        } 
        return f;   
    }
    
    int peek() {
    if (s2.empty()) {
        while (!s1.empty()) {
            s2.push(s1.top());
            s1.pop();
        }
    }
    return s2.top(); // Now it returns the correct front of the queue
    }
    
    bool empty() {
        if(s1.empty() && s2.empty()){
            return true;
        }
        return false;
    }
};
```


