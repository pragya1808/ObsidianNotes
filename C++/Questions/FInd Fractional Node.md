

## *Problem statement*
https://www.geeksforgeeks.org/problems/find-nk-th-node-in-linked-list/1
## *Approach*

## *Code*
```c++
#include<cmath>
class Solution {
  public:
    int fractional_node(struct Node *head, int k) {
            int n = 0;
            Node* temp = head;
            // Step 1: Count the total number of nodes
            while (temp != nullptr) {
                n++;
                temp = temp->next;
            }
            // Step 2: Calculate the ceil(n / k)
            int index = ceil((double)n / k);
            // Step 3: Traverse again to the (n/k)th node
            temp = head;
            for (int i = 1; i < index; i++) {
                if (temp != nullptr) {
                    temp = temp->next;
                }
            }
            return temp ? temp->data : -1; 
        
    }
};
```


