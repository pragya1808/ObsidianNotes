

## *Problem statement*
https://leetcode.com/problems/kth-smallest-element-in-a-bst/
## *Approach*
The idea behind this solution is that, inorder traversal of BST produces sorted lists.
While traversing the BST in inorder, keep track of the number of elements visited.
![[Pasted image 20250713161443.png]]
![[Pasted image 20250713161502.png]]
## *Code*
```cpp
class Solution {
public:
    int helper(TreeNode* root, int k, int &count){
        if(!root){
            return -1;
        }
        int left = helper(root->left,k,count);
        if(left!=-1){
            return left;
        }
        if(++count==k){
            return root->val;
        }
        return helper(root->right,k,count);
    }
    int kthSmallest(TreeNode* root, int k) {
        int count=0;
        return helper(root,k,count);
    }
};
```
