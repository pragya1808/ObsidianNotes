

## *Problem statement*
Given a binary tree with N number of nodes, check if that input tree is BST (Binary Search Tree). If yes, return true, return false otherwise.
**Note:**
```
Duplicate elements should be kept in the right subtree.
```
**Constraints :**
```
0 <= Number of edges <= 10^5
Time Limit: 1 second
```
## *Code*
```c++
#include<climits>
class Solution {
public:
    bool helper(TreeNode* root, long long min, long long max){
        if(root==NULL) return true;
        
        // Check if current node violates BST property
        if(root->val <= min || root->val >= max) return false;
        
        // Recursively validate left and right subtrees with updated bounds
        return helper(root->left, min, root->val) && helper(root->right, root->val, max);
    }   
    bool isValidBST(TreeNode* root) {
        return helper(root, LLONG_MIN, LLONG_MAX);
    }
};
```
![[Pasted image 20250710154009.png]]
## *Approach*
###### Incorrect code(and what's wrong with it)
![[Pasted image 20250206113050.png]]
![[Pasted image 20250206113107.png]]![[Pasted image 20250206113128.png]]
![[Pasted image 20250206113149.png]]