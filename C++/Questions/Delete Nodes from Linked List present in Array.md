

## *Problem statement*
https://leetcode.com/problems/delete-nodes-from-linked-list-present-in-array/description/?envType=daily-question&envId=2025-11-04
## *Approach*

## *Code*
```cpp
class Solution {
public:
    ListNode* modifiedList(vector<int>& nums, ListNode* head) {
        unordered_set<int> st(nums.begin(), nums.end());  // store values to remove    
        // dummy node before head
        ListNode* dummy = new ListNode(0);
        dummy->next = head;
        ListNode* curr = dummy;
        
        // traverse the list
        while (curr->next != nullptr) {
            if (st.count(curr->next->val)) {
                // skip the node instead of deleting
                curr->next = curr->next->next;
            } else {
                curr = curr->next;
            }
        }
        
        return dummy->next;
    }
};
```


