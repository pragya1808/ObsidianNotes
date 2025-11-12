

## *Problem statement*
https://www.geeksforgeeks.org/dsa/print-common-nodes-in-two-binary-search-trees/
## *Approach*
https://www.geeksforgeeks.org/dsa/print-common-nodes-in-two-binary-search-trees/
## *Code*
```c++
// C++ program of iterative traversal based method to
// find common elements in two BSTs.

#include <iostream>
#include <stack>
#include <vector>
using namespace std;

// A BST node
struct Node {
    int key;
    struct Node *left, *right;
};

// A utility function to create a new node
Node* newNode(int ele)
{
    Node* temp = new Node;
    temp->key = ele;
    temp->left = temp->right = NULL;
    return temp;
}

// A utility function to do inorder traversal
void inorder(struct Node* root, vector<int> &traversal)
{
    if (root) {
        inorder(root->left, traversal);
        traversal.push_back(root->key);
        inorder(root->right, traversal);
    }
}

// Function two print common elements in given two trees
void printCommon(Node* root1, Node* root2)
{
    vector<int> inorder1, inorder2;
    // Storing inorder traversal of both the trees
    inorder(root1, inorder1);
    inorder(root2, inorder2);
    
    cout << "Tree 1 : " << endl;
    for(int i = 0; i < inorder1.size(); i++){
        cout << inorder1[i] << " ";
    }
    cout << endl;
    
    cout << "Tree 2 : " << endl;
    for(int i = 0; i < inorder2.size(); i++){
        cout << inorder2[i] << " ";
    }
    cout << endl;
    
    cout << "Common Nodes: " << endl;
    
    // Using two pointers calculating common nodes in both the traversals
    int i = 0, j = 0;
    while(i < inorder1.size() && j < inorder2.size()){
        if(inorder1[i] == inorder2[j]){
            cout << inorder1[i] << " ";
            i++;
            j++;
        }
        else if(inorder1[i] < inorder2[j]){
            i++;
        }
        else{
            j++;
        }
    }
}

// A utility function to insert a new Node 
// with given key in BST
struct Node* insert(struct Node* node, int key)
{
    // If the tree is empty, return a new Node
    if (node == NULL)
        return newNode(key);

    // Otherwise, recur down the tree
    if (key < node->key)
        node->left = insert(node->left, key);
    else if (key > node->key)
        node->right = insert(node->right, key);

    // Return the (unchanged) Node pointer
    return node;
}

// Driver program
int main()
{
    // Create first tree as shown in example
    Node* root1 = NULL;
    root1 = insert(root1, 5);
    root1 = insert(root1, 1);
    root1 = insert(root1, 10);
    root1 = insert(root1, 0);
    root1 = insert(root1, 4);
    root1 = insert(root1, 7);
    root1 = insert(root1, 9);

    // Create second tree as shown in example
    Node* root2 = NULL;
    root2 = insert(root2, 10);
    root2 = insert(root2, 7);
    root2 = insert(root2, 20);
    root2 = insert(root2, 4);
    root2 = insert(root2, 9);

    printCommon(root1, root2);

    return 0;
}
```


