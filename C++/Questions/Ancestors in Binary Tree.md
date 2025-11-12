

## *Problem statement*
https://www.geeksforgeeks.org/problems/ancestors-in-binary-tree/1
## *Approach*
Apart from the Depth First Search of this tree, we can use the following recursive way
to print the ancestors.
## *Code*
type1:

type2:
```c++
class Solution {
  public:
    // Function should return all the ancestor of the target node
    bool dfs(struct Node *root,int target, vector<int>&res){
        if(root==NULL){
            return false;
        }
        if(root->data==target){
            return true;
        }
        if (dfs(root->left, target, res)) {
            res.push_back(root->data);
            return true;
        }
        if (dfs(root->right, target, res)) {
            res.push_back(root->data);
            return true;
        }
        return false;
    }
    vector<int> Ancestors(struct Node *root, int target) {
        // Code here
        vector<int>result;
        dfs(root,target,result);
        return result;
        
    }
};
```


