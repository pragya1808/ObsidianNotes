

## *Problem statement*
https://www.geeksforgeeks.org/problems/find-length-of-loop/1
## *Approach*
![[Pasted image 20250616150551.png]]
## *Code*
```c++
/*
struct Node {
    int data;
    struct Node *next;
    Node(int x) {
        data = x;
        next = NULL;
    }
};

*/
class Solution {
  public:
    // Function to find the length of a loop in the linked list.
    int countNodesinLoop(Node *head) {
        // Code here
        bool cycle=false;
        Node *slowptr=head;
        Node *fastptr=head;
        while(slowptr && fastptr && fastptr->next){
            slowptr=slowptr->next;
            fastptr=fastptr->next->next;
            if(slowptr==fastptr){
                cycle=true;
                break;
            }
        }
        int counter=0;
        if(cycle){
            //we have to increase fastptr once firt as initially slowptr==fastptr
            //so while loop will never start
            fastptr=fastptr->next;
            counter++;
            while(slowptr!=fastptr){
                fastptr=fastptr->next;
                counter++;
            }
            return counter;
        }
        return 0;
    }
};
```