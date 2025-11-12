

## *Problem statement*
https://www.geeksforgeeks.org/problems/check-if-tree-is-isomorphic/1
## *Approach*
### ✅ Correct Approach:
1. If both trees are `NULL`, they are isomorphic.
2. If only one is `NULL`, they are **not** isomorphic.
3. If the data at root nodes doesn't match, they are **not** isomorphic.
4. Recursively check:
    - **No Swap**: left-left and right-right are isomorphic.
    - **Swap**: left-right and right-left are isomorphic.
## *Code*
```c++
class Solution {
public:
    bool isIsomorphic(Node *n1, Node *n2) {
        if (!n1 && !n2) return true;
        if (!n1 || !n2) return false;
        if (n1->data != n2->data) return false;

        return (
            (isIsomorphic(n1->left, n2->left) && isIsomorphic(n1->right, n2->right)) ||
            (isIsomorphic(n1->left, n2->right) && isIsomorphic(n1->right, n2->left))
        );
    }
};
```


