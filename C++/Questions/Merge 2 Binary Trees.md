

## *Problem statement*
https://leetcode.com/problems/merge-two-binary-trees/submissions/1699257056/
## *Approach*

## *Code*
```cpp
class Solution {
public:    
    
    TreeNode* mergeTrees(TreeNode* root1, TreeNode* root2) {
        if (!root1 && !root2) return nullptr;
        if(root1 && !root2){
            return root1;
        }else if(!root1 && root2){
            return root2;
        }else if(root1 && root2){
            root1->val+=root2->val;
        }
        root1->left=mergeTrees(root1->left,root2->left);
        root1->right=mergeTrees(root1->right,root2->right);
        return root1;
    }
};
```


