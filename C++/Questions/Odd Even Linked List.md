

## *Problem statement*
https://leetcode.com/problems/odd-even-linked-list/
## *Approach*
![[Pasted image 20250616182032.png]]
![[Pasted image 20250619172630.png]]
## *Code*
```c++
class Solution {
public:
    ListNode* oddEvenList(ListNode* head) {
        if (head == NULL || head->next == NULL || head->next->next == NULL) {
            return head;
        }
        ListNode* odd = head;
        ListNode* even = head->next;
        ListNode* evenHead = even;
        ListNode* temp = head->next->next;
        int counter = 3;
        while (temp != NULL) {
            ListNode* next = temp->next;
            if (counter % 2 != 0) {
                odd->next = temp;
                odd = odd->next;
            } else {
                even->next = temp;
                even = even->next;
            }
            counter++;
            temp = next;
        }
        odd->next = evenHead;   // Connect end of odd list to start of even list
        even->next = nullptr;   // Important! Terminate the even list
        return head;            // oddHead = head already
    }
};

```


