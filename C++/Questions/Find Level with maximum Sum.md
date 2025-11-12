

## *Problem statement*
https://leetcode.com/problems/maximum-level-sum-of-a-binary-tree/submissions/1686027978/
## *Approach*
The logic is very much similar to finding the number of levels. The only change is, weneed to keep track of the sums as well.
## *Code*
```c++
/*Definition for a binary tree node.
 struct TreeNode {
     int val;
     TreeNode *left;
     TreeNode *right;
     TreeNode() : val(0), left(nullptr), right(nullptr) {}
     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 };*/
 
 #include<queue>
class Solution {
public:
    int maxLevelSum(TreeNode* root) {
        queue<TreeNode*>q;
        if(root==NULL){
            return 0;
        }
        q.push(root);
        int level=1;
        int maxlevel=1;
        int maxsum=root->val;
        int currentsum=0;
        q.push(NULL);
        while(!q.empty()){
            TreeNode* temp=q.front();
            q.pop();
            if(temp==NULL){
                if(currentsum>maxsum){
                    maxsum=currentsum;
                    maxlevel=level;
                }
                currentsum=0;
                if(!q.empty()){
                    q.push(NULL);
                }
                level+=1;
            }else{
                currentsum+=temp->val;
                if(temp->left){
                    q.push(temp->left);
                }
                if(temp->right){
                    q.push(temp->right);
                }
            }
        }
        return maxlevel;
    }
};
```


