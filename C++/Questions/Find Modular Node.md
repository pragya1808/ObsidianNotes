

## *Problem statement*
https://www.geeksforgeeks.org/problems/modular-node/1
## *Approach*
![[Pasted image 20250619173932.png]]
## *Code*

```c++
class Solution {
  public:
    int modularNode(Node *head, int k) {
        if(k<=0){
            return NULL;
        }
        int res=-1;
        int counter=1;
        while(head!=NULL){
            if(counter%k==0){
                res=head->data;
            }
            counter++;
            head=head->next;
        }
        return res;
    }
};
```

