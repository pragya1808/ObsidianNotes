

## *Problem statement*
Given a singly linked list of integers, reverse it using recursion and return the head to the modified list. You have to do this in O(N) time complexity where N is the size of the linked list.
 **Note :**
```
No need to print the list, it has already been taken care. Only return the new head to the list.
```
## *Code*
```c++

class Solution {

public:

ListNode* reverseList(ListNode* head) {

if(head==NULL || head->next==NULL){

return head;

}

ListNode *second=head->next;

head->next=NULL;

ListNode *reverse=reverseList(second);

second->next=head;

return reverse;

}

};
```
## *Approach*

![[Pasted image 20250119142803.png]]
![[Pasted image 20250119142824.png]]
