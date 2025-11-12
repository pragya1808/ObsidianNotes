

## *Problem statement*
https://leetcode.com/problems/min-stack/
## *Approach*
![[Pasted image 20250621225308.png]]
## *Code*

```cpp
#include<stack>
class MinStack {
public:
    stack<int> main;
    stack<int>aux;
    MinStack() {
        
    }
    
    void push(int val) {
        main.push(val);
        if(aux.empty() || aux.top()>=val){
            aux.push(val);
        }
        
    }
    
    void pop() {
        if(!aux.empty() && main.top()==aux.top()){
            aux.pop();
        }
        main.pop();
    }
    
    int top() {
        return main.top();
    }
    
    int getMin() {
        return aux.top();
    }
};
```

## space optimised solution
```cpp
class MinStack {
public:
vector<int>v;
    MinStack() {
        
    }
    
    void push(int val) {
        v.push_back(val);
    }
    
    void pop() {
        v.pop_back();
    }
    
    int top() {
        return v[v.size()-1];
    }
    
    int getMin() {
      int mn=v[0];
      for(int i=1;i<v.size();i++)mn=min(mn,v[i]);
      return mn;
    }
};
```