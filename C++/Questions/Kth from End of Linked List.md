

## *Problem statement*
https://www.geeksforgeeks.org/problems/nth-node-from-end-of-linked-list/1
## *Approach*

## *Code*

```c++
class Solution {
  public:
    int getKthFromLast(Node *head, int k) {
        // Your code here
        Node *temp =head;
        int len=0;
        while(temp!=NULL){
            temp=temp->next;
            len+=1;
            
        }
        // cout<<len;
        if(k>len){
            return -1;
        }
        temp=head;
        int k_begin=len-k;
        int counter=0;
        while(counter!=k_begin){
            counter++;
            temp=temp->next;
        }
        return temp->data;
    }
};
```

