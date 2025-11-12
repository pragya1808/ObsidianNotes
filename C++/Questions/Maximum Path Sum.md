

## *Problem statement*
https://leetcode.com/problems/binary-tree-maximum-path-sum/
## *Approach*
https://chatgpt.com/share/687549f7-48cc-8011-a00c-4ca4dabac80c
## *Code*
```cpp
#include <climits>

class Solution {
public:
    int maxval = INT_MIN;
    int helper(TreeNode* root) {
        if (root == NULL) return 0;
        int left = max(0, helper(root->left));   // ignore negative paths
        int right = max(0, helper(root->right)); // ignore negative paths
        // Update maxval if this node's path (left + root + right) is higher
        maxval = max(maxval, left + right + root->val);

        // Return max path sum **going down** (only one side allowed)
        return max(left, right) + root->val;
    }
    int maxPathSum(TreeNode* root) {
        helper(root);
        return maxval;
    }
};

```