

## *Problem statement*
Merge k sorted lists with total of n elements: We are given k sorted lists with total n inputs in all the lists. Give an algorithm to merge them into one single sorted list.
## *Approach*
https://chatgpt.com/share/687751ae-6c00-8011-ba0e-2c82b6e5b24e
![[Pasted image 20250716013727.png]]
![[Pasted image 20250716013745.png]]
![[Pasted image 20250716013800.png]]

## *Code*

```cpp
 #include <iostream>
#include <queue>
#include <vector>

class Solution {
public:
    struct compare {
    bool operator()(ListNode* a, ListNode* b) {
        return a->val > b->val;
    }
};
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        std::priority_queue<ListNode*, std::vector<ListNode*>, compare>pq;
        for(int i=0;i<lists.size();i++){
            if(lists[i]){
            pq.push(lists[i]);
            }
        }
        ListNode* dummy= new ListNode(-1);
        ListNode* tail=dummy;
        ;
        while(!pq.empty()){
            ListNode* newnode=pq.top();
            pq.pop();
            tail->next=newnode;
            tail=tail->next;
            if(newnode->next){
                pq.push(newnode->next);
            }
        }
        return dummy->next;
    }
};
```

