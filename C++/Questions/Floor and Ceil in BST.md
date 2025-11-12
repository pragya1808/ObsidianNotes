

## *Problem statement*
https://www.geeksforgeeks.org/problems/floor-in-bst/1
## *Approach*
for floor:
- If `root->data == x`, return it (floor is found).
    
- If `root->data < x`, it could be the floor → store it and go right for better candidate.
    
- If `root->data > x`, discard it and go left.
## *Code*
for floor:
```c++
class Solution {
public:
    int floor(Node* root, int x) {
        int res = -1;
        while (root) {
            if (root->data == x) {
                return root->data;
            }
            if (root->data < x) {
                res = root->data;        // possible floor, go right
                root = root->right;
            } else {
                root = root->left;       // too big, go left
            }
        }
        return res;
    }
};
```
for ceil:
```c++
int findCeil(Node* root, int input) {
    int res=-1;
    // Your code here
    while(root){
        if(root->data==input){
            return root->data;
        }
        if(root->data>input){
            res=root->data;
            root=root->left;
        }else{
            root=root->right;
        }
    }
    return res;
}
```