

## *Problem statement*
https://www.geeksforgeeks.org/dsa/in-place-conversion-of-sorted-dll-to-balanced-bst/
## *Approach*
https://chatgpt.com/share/6872b3de-84f0-8011-ae3f-ee665f192ead
1) Get the Middle of the linked list and make it root.
2) Recursively do same for left half and right half.
       a) Get the middle of left half and make it left child of the root
          created in step 1.
       b) Get the middle of right half and make it right child of the
          root created in step 1.
**Method 2 (Tricky)**   
The method 1 constructs the tree from root to leaves. In this method, we construct from leaves to root. The idea is to insert nodes in BST in the same order as they appear in Doubly Linked List, so that the tree can be constructed in O(n) time complexity. We first count the number of nodes in the given Linked List. Let the count be n. After counting nodes, we take left n/2 nodes and recursively construct the left subtree. After left subtree is constructed, we assign middle node to root and link the left subtree with root. Finally, we recursively construct the right subtree and link it with root.   
While constructing the BST, we also keep moving the list head pointer to next so that we have the appropriate pointer in each recursive call. 

Following is the implementation of method 2. The main code which creates Balanced BST is highlighted.
## *Code*
unoptimised(O(nlogn))
```c++
class Solution {
public:
    // Helper function to find the middle node
    DLLNode* findMiddle(DLLNode* head) {
        if (!head || !head->next) return head;

        DLLNode* slow = head;
        DLLNode* fast = head;

        while (fast->next && fast->next->next) {
            slow = slow->next;
            fast = fast->next->next;
        }
        return slow;
    }

    DLLNode* DLLtoBalancedBST(DLLNode* head) {
        if (!head || !head->next)
            return head;

        DLLNode* mid = findMiddle(head);

        // Split list into two parts
        DLLNode* leftHead = head;
        DLLNode* rightHead = mid->next;

        // Break connections
        if (mid->prev) {
            mid->prev->next = NULL;
            mid->prev = NULL;
        }
        if (rightHead)
            rightHead->prev = NULL;
        mid->next = NULL;

        // Recursively build left and right subtrees
        mid->prev = DLLtoBalancedBST(leftHead == mid ? NULL : leftHead);
        mid->next = DLLtoBalancedBST(rightHead);

        return mid;
    }
};

```
optimised(O(n))
```c++
class Solution {
public:
    Node* current;  // global pointer to DLL

    // Count number of nodes in DLL
    int countNodes(Node* head) {
        int count = 0;
        while (head) {
            count++;
            head = head->next;
        }
        return count;
    }

    // Build BST from DLL using in-order simulation
    TreeNode* buildBST(int n) {
        if (n <= 0) return NULL;

        // Recursively build the left subtree
        TreeNode* left = buildBST(n / 2);

        // Use current node as root
        TreeNode* root = new TreeNode(current->data);
        root->left = left;

        // Move to next DLL node
        current = current->next;

        // Recursively build the right subtree
        root->right = buildBST(n - n / 2 - 1);

        return root;
    }

    TreeNode* sortedDLLToBST(Node* head) {
        int n = countNodes(head);
        current = head;
        return buildBST(n);
    }
};

```

