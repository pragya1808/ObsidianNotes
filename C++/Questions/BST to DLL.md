## *Problem statement*

## *Approach*
https://chatgpt.com/share/6872744f-2e74-8011-8944-fd2a059b0e5d
## *Code*
```c++
class Solution {
public:
    Node* helper(Node* root, Node*& tail) {
        if (root == NULL) {
            tail = NULL;
            return NULL;
        }

        Node *left, *right, *ltail, *rtail;

        left = helper(root->left, ltail);
        right = helper(root->right, rtail);

        root->left = ltail;
        root->right = right;

        if (!right) {
            tail = root;
        } else {
            right->left = root;
            tail = rtail;
        }
        if (!left) {
            return root;
        } else {
            ltail->right = root;
            return left;
        }
    }
    Node* bToDLL(Node* root) {
        Node* tail = NULL;
        return helper(root, tail);
    }
};





```


