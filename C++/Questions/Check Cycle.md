

## *Problem statement*
https://leetcode.com/problems/linked-list-cycle/
## *Approach*

![[Pasted image 20250615211750.png]]
approach 2 Floyd cycle finding algorithm
## *Code*
```c++
```cpp
class Solution {
public:
    bool hasCycle(ListNode *head) {
        ListNode *slowptr=head;
        ListNode *fastptr=head;
        while(slowptr && fastptr && fastptr->next){
            slowptr=slowptr->next;
            fastptr=fastptr->next->next;
            if(slowptr==fastptr){
                return true;
            }
        }
        return false;
    }
};
```
```
