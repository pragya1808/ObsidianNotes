

## *Problem statement*
https://leetcode.com/problems/invert-binary-tree/submissions/1686217004/
## *Approach*
![[Pasted image 20250704193622.png]]

## *Code*
```cpp
class Solution {
public:
    TreeNode* invertTree(TreeNode* root) {
        if (root==nullptr){return root;}
        if (root->left==nullptr and root->right==nullptr){return root;}
        TreeNode* tmp = root->left;
        root->left = root->right;
        root->right = tmp;
        invertTree(root->left);
        invertTree(root->right);
        return root;
    }
};
```


