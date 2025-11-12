

## *Problem statement*
https://leetcode.com/problems/merge-k-sorted-lists/?envType=problem-list-v2&envId=divide-and-conquer
## *Approach*
![[Pasted image 20250908225937.png]]
![[Pasted image 20250908230103.png]]

## *Code*
```cpp
class Solution {
public:
    struct compare {
        bool operator()(pair<ListNode*, int>& a, pair<ListNode*, int>& b) {
            return a.first->val > b.first->val; // min-heap
        }
    };

    ListNode* mergeKLists(vector<ListNode*>& lists) {
        priority_queue<pair<ListNode*, int>, vector<pair<ListNode*, int>>, compare> pq;

        // Push the head of each list into the priority queue
        for (int i = 0; i < lists.size(); i++) {
            if (lists[i]) {
                pq.push({lists[i], i});
            }
        }

        ListNode* dummy = new ListNode(-1);
        ListNode* tail = dummy;

        while (!pq.empty()) {
            auto [node, idx] = pq.top(); pq.pop();
            tail->next = node;
            tail = tail->next;

            if (node->next) {
                pq.push({node->next, idx});
            }
        }

        return dummy->next;
    }
};
```
