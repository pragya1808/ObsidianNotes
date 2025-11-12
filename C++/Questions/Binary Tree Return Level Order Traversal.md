

## *Problem statement*
https://leetcode.com/problems/binary-tree-level-order-traversal/
## *Approach*
like levelwise BFS
## *Code*
```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */
class Solution {
public:
    vector<vector<int>> levelOrder(TreeNode* root) {
        vector<vector<int>>Result;
        queue<TreeNode*>q;
        if(!root){
            return Result;
        }
        q.push(root);
        while(!q.empty()){
              int levelSize = q.size();
               vector<int> level;
               for(int i=0;i<levelSize;i++){
                    root=q.front();
                    q.pop();
                    if(root->left!=NULL) {
                        q.push(root->left);
                    }
                    if(root->right!=NULL){
                        q.push(root->right);
                    }
                    level.push_back(root->val);
               }
               Result.push_back(level);
        }
       return Result;
    }
};
```



