

## *Problem statement*
https://www.geeksforgeeks.org/problems/minimum-element-in-bst/1
## *Approach*

## *Code*
```c++
class Solution {
  public:
    int minValue(Node* root) {
        // Code here
        if(root==NULL){
            return NULL;
        }else if(root->left==NULL){
            return root->data;
        }
        else{
            return minValue(root->left);
        }
    }
};
```


