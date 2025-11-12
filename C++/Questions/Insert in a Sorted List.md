

## *Problem statement*
https://www.geeksforgeeks.org/problems/insert-in-a-sorted-list/1
## *Approach*
## *Code*
```c++
/*
structure of the node of the list is as
struct Node
{
    int data;
    struct Node* next;

    Node(int x){
        data = x;
        next = NULL;
    }
};
*/

class Solution {
  public:
    // Should return head of the modified linked list
    Node* sortedInsert(Node* head, int key) {
        // Code here
        Node *newnode=new Node(key);
        if(head->data>key){
            newnode->next=head;
            head=newnode;
            return head;
        }
        Node *temp=head;
        //traverse the list until you find a node with greater value than the key
        while(temp->next != NULL && temp->next->data < key){
            temp=temp->next;
        }
        if(temp->next==NULL){
            temp->next=newnode;
            return head;
        }
        Node *nextnode=temp->next;
        temp->next=newnode;
        newnode->next=nextnode;
        
        return head;
    }
};


```


