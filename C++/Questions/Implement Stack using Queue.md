

## *Problem statement*

## *Approach*
![[stack using queue]]
## *Code*
```cpp
#include<queue>
class MyStack {
public:
    MyStack() {
        
    }
    queue<int>q1;
    queue<int>q2;
    void push(int x) {
        if(q1.empty()){
            q2.push(x);
        }else{
            q1.push(x);
        }
    }
    
    int pop() {
        int i,size;
        if(!q1.empty()){
            size=q1.size();
            i=0;
            while(i<size-1){
                int f=q1.front();
                q2.push(f);
                q1.pop();
                i++;
            }
            int front=q1.front();
            q1.pop();
            return front;

        }else{
            size=q2.size();
            i=0;
            while(i<size-1){
                int f=q2.front();
                q1.push(f);
                q2.pop();
                i++;
            }
            int front=q2.front();
            q2.pop();
            return front;
        }
    }
    
    int top() {
        int val;
        if (!q1.empty()) {
            int size = q1.size();
            for (int i = 0; i < size; ++i) {
                val = q1.front();
                q2.push(val);
                q1.pop();
            }
        } else {
            int size = q2.size();
            for (int i = 0; i < size; ++i) {
                val = q2.front();
                q1.push(val);
                q2.pop();
            }
        }
        return val;
    }
    
    bool empty() {
        if(q1.empty() && q2.empty()){
            return true;
        }
        return false;
    }
};
```



