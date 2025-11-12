

## *Problem statement*
https://www.geeksforgeeks.org/problems/deletion-in-a-binary-tree/1
## *Approach*
![[Pasted image 20250703210532.png]]
## *Code*
```c++
#include <queue>
using namespace std;

/*
Structure of the tree node is:
struct Node {
    int data;
    Node* left, * right;
};
*/

class Solution {
  public:
    Node* deepestNode(Node* root) {
        if (!root) return nullptr;

        queue<Node*> q;
        q.push(root);
        Node* res = nullptr;

        while (!q.empty()) {
            Node* f = q.front();
            q.pop();
            res = f;

            if (f->left) q.push(f->left);
            if (f->right) q.push(f->right);
        }

        return res;
    }

    void deleteDeepest(Node* root, Node* d_node) {
        queue<Node*> q;
        q.push(root);

        while (!q.empty()) {
            Node* temp = q.front();
            q.pop();

            if (temp->left) {
                if (temp->left == d_node) {
                    delete temp->left;
                    temp->left = nullptr;
                    return;
                } else {
                    q.push(temp->left);
                }
            }

            if (temp->right) {
                if (temp->right == d_node) {
                    delete temp->right;
                    temp->right = nullptr;
                    return;
                } else {
                    q.push(temp->right);
                }
            }
        }
    }

    Node* deleteNode(Node* root, int key) {
        if (!root) return nullptr;

        if (!root->left && !root->right) {
            if (root->data == key) {
                delete root;
                return nullptr;
            } else return root;
        }

        queue<Node*> q;
        q.push(root);
        Node* temp = nullptr;
        Node* keyNode = nullptr;

        while (!q.empty()) {
            temp = q.front();
            q.pop();

            if (temp->data == key) keyNode = temp;

            if (temp->left) q.push(temp->left);
            if (temp->right) q.push(temp->right);
        }

        if (keyNode) {
            Node* dNode = deepestNode(root);
            keyNode->data = dNode->data;
            deleteDeepest(root, dNode);
        }

        return root;
    }
};
```



