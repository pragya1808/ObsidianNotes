

## *Problem statement*
https://leetcode.com/problems/linked-list-cycle-ii/
## *Approach*
extension of [[Check Cycle]]
![[Pasted image 20250616135845.png]]
![[Pasted image 20250616141913.png]]

## *Code*
```c++
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode(int x) : val(x), next(NULL) {}
 * };
 */

class Solution {
public:
    ListNode *detectCycle(ListNode *head) {
        bool cycle = false;
        ListNode *slowptr = head;
        ListNode *fastptr = head;
        // Detect cycle using Floyd’s Tortoise and Hare algorithm
        while (slowptr && fastptr && fastptr->next) {
            slowptr = slowptr->next;
            fastptr = fastptr->next->next;
            if (slowptr == fastptr) {
                cycle = true;
                break;
            }
        }
        // If a cycle is found, find the entry point
        if (cycle) {
            slowptr = head;
            while (slowptr != fastptr) {
                slowptr = slowptr->next;
                fastptr = fastptr->next;
            }
            return slowptr; // Start of the cycle
        }
        return NULL; // No cycle
    }
};

```


