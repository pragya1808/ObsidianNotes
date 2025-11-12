

## *Problem statement*
https://www.geeksforgeeks.org/problems/pairwise-consecutive-elements/1
## *Approach*
https://chatgpt.com/c/68596de5-add4-8011-a7c3-7e3e8c156b4e
## *Code*

```c++
// your task is to complete the function
// function should return true/false or 1/0
#include<stack>
#include<queue>
bool pairWiseConsecutive(stack<int> s) {
    
    bool pair=true;
    // Code here
    queue<int> q;
    // while(!s.empty()){
    //     int t=s.top();
    //     s.pop();
    //     q.push(t);
    // }
    // while(!q.empty()){
    //     int f=q.front();
    //     q.pop();
    //     s.push(f);
    // }
    while(!s.empty()){
        int n=s.top();
        s.pop();
        q.push(n);
        if(!s.empty()){
            int m=s.top();
            s.pop();
            q.push(m);
            if(abs(n-m)!=1){
                pair=false;
            }
        }
    }
    while(!q.empty()){   //This part is to restore the stack to it's
        int f=q.front(); // original configuration
        s.push(f);
        q.pop();
    }
    return pair;
}
```

