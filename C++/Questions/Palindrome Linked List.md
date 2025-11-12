

## *Problem statement*
You have been given a head to a singly linked list of integers. Write a function check to whether the list given is a 'Palindrome' or not.
**Constraints :**
```
1 <= t <= 10^2
0 <= M <= 10^5
Time Limit: 1sec

Where 'M' is the size of the singly linked list.
```
## *Code*
```cpp
class Solution {
public:
    bool isPalindrome(ListNode* head) {
        if(head==NULL || head->next==NULL){
            return true;
        }
        ListNode *slowptr=head;
        ListNode *fastptr=head;
        while(fastptr!=NULL && fastptr->next!=NULL){
            slowptr=slowptr->next;
            fastptr=fastptr->next->next;
        }
        ListNode *prev=NULL;
        ListNode *curr=slowptr;
        while(curr!=NULL){
            ListNode *next=curr->next;
            curr->next=prev;
            prev=curr;
            curr=next;
        }
        ListNode *left=head;
        ListNode *right=prev;
        while(right!=NULL){
            if(left->val!=right->val){
                return false;
            }
            left=left->next;
            right=right->next;
        }
        return true;
    }
};
```

![[Pasted image 20250127134351.png]]
![[Pasted image 20250127134402.png]]

## *Approach*
first find the middle elements
the reverse all the elements including and after the middle element
then compare the two linked lists
![[Pasted image 20250119181209.png]]
