

## *Problem statement*
https://leetcode.com/problems/maximum-depth-of-binary-tree/submissions/1685118483/
## *Approach*

## *Code*
```cpp
class Solution {
public:
    int maxDepth(TreeNode* root) {
        int level=0;
        queue<TreeNode*>q;
        if(!root){
            return 0;
        }
        q.push(root);
        while(!q.empty()){
            int size=q.size();
            for(int i=0;i<size;i++){
                root=q.front();
                q.pop();
                if(root->left){
                    q.push(root->left);
                }
                if(root->right){
                    q.push(root->right);
                }
            }
            level++;
        }
        return level;
    }
};
```


