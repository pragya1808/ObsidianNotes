

## *Problem statement*
https://leetcode.com/problems/reverse-nodes-in-k-group/description/
## *Approach*

## *Code*
```c++
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode() : val(0), next(nullptr) {}
 *     ListNode(int x) : val(x), next(nullptr) {}
 *     ListNode(int x, ListNode *next) : val(x), next(next) {}
 * };
 */
class Solution {
public:
    ListNode* reverseKGroup(ListNode* head, int k) {
        if(k==0 || k==1){
            return head;
        }
        int len=0;
        ListNode *temp=head;
        while(temp!=NULL){
            len++;
            temp=temp->next;
        }
        if(len<k){
            return head; //no reversal needed 
            //if we need the remaining less than k node to be reversed then we
            //will delete this condition
        }
        int count=0;
        ListNode *prev=NULL;
        ListNode *current=head;
        ListNode *fwd=NULL;
        while(count<k && current!=NULL){
            fwd=current->next;
            current->next=prev;
            prev=current;
            current=fwd;
            count++;
        }
        if(fwd!=NULL){
            head->next=reverseKGroup(fwd,k);
        }
        return prev;
    }
};

```


