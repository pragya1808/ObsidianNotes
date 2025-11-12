

## *Problem statement*
Given a binary search tree, check whether it is an AVL tree or not?
## *Approach*
Let us assume that IsAVL is the function which checks whether the given binary search tree is an AVL tree or not. IsAVL returns –1 if the tree is not an AVL tree. During the checks each node sends its height to its parent.
## *Code*
```c++
int IsAVL(BinarySearchTreeNode* root) {
    int left, right;
    if (!root)
        return 0;
    left = IsAVL(root->left);
    if (left == -1)
        return -1;
    right = IsAVL(root->right);
    if (right == -1)
        return -1;
    if (abs(left - right) > 1)
        return -1;
    return Max(left, right) + 1;
}
```


