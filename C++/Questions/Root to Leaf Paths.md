

## *Problem statement*
https://chatgpt.com/c/6867a923-04fc-8011-b99b-0efd2848f3c5
## *Approach*
![[Pasted image 20250704165757.png]]
![[Pasted image 20250704165817.png]]

## *Code*

1.
```cpp
class Solution {
public:
    void dfs(TreeNode* root, string path, vector<string>&res){
        if(root==NULL){
            return;
        }
        if(!path.empty()){
            path+="->";
        }
        path+=to_string(root->val);
        if (!root->left && !root->right) {
            res.push_back(path);
            return;
        }
        dfs(root->left,path,res);
        dfs(root->right,path,res);
    }
    vector<string> binaryTreePaths(TreeNode* root) {
        vector<string> result;
        dfs(root, "", result);
        return result;
    }
};
```
2.
```cpp
class Solution {
public:
    void findPath(TreeNode* node, vector<string>& ans, string temp) {
        temp += to_string(node->val);  // Add the current node value to the path
        if (node->left) findPath(node->left, ans, temp + "->");  // Traverse left
        if (node->right) findPath(node->right, ans, temp + "->"); // Traverse right
        if (!node->left && !node->right) ans.push_back(temp);  // Add path if leaf node
    }

    vector<string> binaryTreePaths(TreeNode* root) {
        vector<string> ans;
        if (root) findPath(root, ans, "");  // Start traversal from the root
        return ans;
    }
};
```

