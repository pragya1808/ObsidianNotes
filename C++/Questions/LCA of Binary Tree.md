

## *Problem statement*
https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/
![[Pasted image 20250210134723.png]]
![[Pasted image 20250210134738.png]]
![[Pasted image 20250210134810.png]]

## *Code*
```cpp
class Solution {
public:
    TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
        if (root == nullptr){
            return nullptr;
        }

        if (root == p || root == q){
            return root;
        }

        TreeNode* left = lowestCommonAncestor(root->left, p, q);
        TreeNode* right = lowestCommonAncestor(root->right, p, q);

        if (left != nullptr && right != nullptr){
            return root;
        }
        
        if(left != nullptr){
            return left;
        } else {
            return right;
        }
    }
};
```
## *Approach*

![[Pasted image 20250210134905.png]]
