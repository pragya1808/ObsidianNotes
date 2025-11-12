![[Pasted image 20250203143352.png]]
```c++
class Solution {
public:
    pair<int, int> helper(TreeNode* root) {
        if (!root) return {0, 0};

        pair<int, int> left = helper(root->left);
        pair<int, int> right = helper(root->right);

        int lh = left.first;
        int rh = right.first;
        int ld = left.second;
        int rd = right.second;

        int height = 1 + max(lh, rh);
        int diameter = max({ld, rd, lh + rh});

        return {height, diameter};
    }

    int diameterOfBinaryTree(TreeNode* root) {
        return helper(root).second;
    }
};

```