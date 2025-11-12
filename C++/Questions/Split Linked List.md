

## *Problem statement*
https://leetcode.com/problems/split-linked-list-in-parts/
## *Approach*

## *Code*

```c++
class Solution {
public:
    vector<ListNode*> splitListToParts(ListNode* head, int k) {
        vector<ListNode*> res(k, nullptr);
        
        // Step 1: Count length of list
        int len = 0;
        ListNode* temp = head;
        while (temp != nullptr) {
            len++;
            temp = temp->next;
        }

        int nodesperpart = len / k;
        int extras = len % k;

        ListNode* curr = head;
        for (int i = 0; i < k && curr != nullptr; i++) {
            res[i] = curr;
            int currpartsize = nodesperpart + (i < extras ? 1 : 0); // use extra for first few parts
            
            // Traverse to the end of this part
          //J=1 start since the first node is already included
            for (int j = 1; j < currpartsize && curr != nullptr; j++) {
                curr = curr->next;
            }
            // Break the current part
            if (curr) {
                ListNode* next = curr->next;
                curr->next = nullptr;
                curr = next;
            }
        }
        return res;
    }
};

```

