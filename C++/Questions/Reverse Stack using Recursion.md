

## *Problem statement*
https://www.geeksforgeeks.org/problems/reverse-a-stack/1
## *Approach*
![[Pasted image 20250621234129.png]]
## *Code*
```c++
// User function Template for C++

class Solution {
  public:
   
    void insertAtBottom(stack<int>& s, int item) {
        if (s.empty()) {
            s.push(item);
        } else {
            int temp = s.top();
            s.pop();
            insertAtBottom(s, item);
            s.push(temp);
        }
    }
    void Reverse(stack<int> &st) {
        if(!st.empty()){
            int temp=st.top();
            st.pop();
            Reverse(st);
            insertAtBottom(st,temp);
        }
    }
};
```



