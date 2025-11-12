

## *Problem statement*
https://www.geeksforgeeks.org/problems/sorted-list-to-bst/1
## *Approach*
https://chatgpt.com/share/6872b3de-84f0-8011-ae3f-ee665f192ead
## *Code*

```cpp
/*
struct LNode { //Linked List
    int data;
    struct LNode* next;
    LNode(int x){
        data = x;
        next = NULL; }
};
struct TNode {   //Tree
    int data;
    struct TNode* left;
    struct TNode* right;
    TNode(int x){
        data=x;
        left=right=NULL; }
}; */
```

```c++
class Solution {
  public:
    
    LNode *current;
    
    int countNodes(LNode* head) {
        int count = 0;
        while (head) {
            count++;
            head = head->next;
        }
        return count;
    }
    
    TNode *buildTree(int n){
        if(n<=0){
            return NULL;
        }
        TNode* left = buildTree(n / 2);
        TNode* root = new TNode(current->data);
        current = current->next;
        TNode* right = buildTree(n - n / 2 - 1);

        root->left = left;
        root->right = right;
        
        return root;
    }
    
    TNode *sortedListToBST(LNode *head) {
        int n = countNodes(head);
        current = head;
        return buildTree(n);
        
    }
};
```


