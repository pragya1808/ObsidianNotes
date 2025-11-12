

## *Problem statement*
https://leetcode.com/problems/copy-list-with-random-pointer/submissions/1669358770/
## *Approach*
![[Pasted image 20250619171225.png]]
ques- how to do it w/o taking extra space?
## *Code*
```cpp
#include<unordered_map>
/*
// Definition for a Node.
class Node {
public:
    int val;
    Node* next;
    Node* random;
    
    Node(int _val) {
        val = _val;
        next = NULL;
        random = NULL;
    }
};
*/

class Solution {
public:
    Node* copyRandomList(Node* head) {
        Node *X,*Y;
        unordered_map<Node*,Node*> map;
        X=head;
        while(X!=NULL){
            Y= new Node(X->val);
            Y->next=NULL;
            Y->random=NULL;
            map[X]=Y;
            X=X->next;
        }
        X=head;
        while(X!=NULL){
            Y=map[X];
            Y->next=map[X->next];
            Y->random=map[X->random];
            X=X->next;
        }
        return map[head];
    }
};
```



