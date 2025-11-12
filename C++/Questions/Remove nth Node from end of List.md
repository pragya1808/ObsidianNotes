

## *Problem statement*

## *Approach*

## *Code*
```c++
class Solution {
public:
    ListNode* removeNthFromEnd(ListNode* head, int k) {
        // Count total length
        ListNode *temp = head;
        int len = 0;
        while(temp != NULL) {
            temp = temp->next;
            len++;
        }
        int k_begin = len - k;
        // Case 1: delete head node
        if(k_begin == 0) {
            ListNode* newHead = head->next;
            delete head;
            return newHead;
        }
        // Case 2: delete any node except head
        ListNode *prev = head;
        for(int i = 0; i < k_begin - 1; i++) {
            prev = prev->next;
        }
        ListNode *toDelete = prev->next;
        prev->next = toDelete->next;
        delete toDelete;
        return head;
    }
};

```


