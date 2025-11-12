

## *Problem statement*
https://leetcode.com/problems/add-two-numbers/submissions/1669454641/
the 2 LL are stored in reverse order
## *Approach*

## *Code*
```cpp
class Solution {
public:
    ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
        int carry=0;
        ListNode *temp= new ListNode(0);
        ListNode *current = temp;
        while(l1 || l2 || carry){
            int sum=carry;
            if(l1){
                sum+=l1->val;
                l1=l1->next;
            }
            if(l2){
                sum+=l2->val;
                l2=l2->next;
            }
            carry = sum/10;
            current->next= new ListNode(sum%10);
            current=current->next;
        }
        return temp->next;
    }
};
```


