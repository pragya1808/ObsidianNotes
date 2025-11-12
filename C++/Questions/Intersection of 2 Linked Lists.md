

## *Problem statement*
https://leetcode.com/problems/intersection-of-two-linked-lists/description/
## *Approach*
![[Pasted image 20250616180738.png]]
![[Pasted image 20250616180908.png]]![[Pasted image 20250616180955.png]]
## *Code*
###### using hashmaps
```c++
#include <bits/stdc++.h>
using namespace std;

// Definition for singly-linked list node
struct Node {
    int data;
    Node* next;
    Node(int val) : data(val), next(NULL) {}
};

// Function to find the intersection point of two linked lists
Node* getIntersectionNode(Node* head1, Node* head2) {
    unordered_set<Node*> nodeSet;

    // Insert all nodes of list 1 into the hash set
    Node* temp = head1;
    while (temp != NULL) {
        nodeSet.insert(temp);
        temp = temp->next;
    }
    // Traverse list 2 and check if any node is in the hash set
    temp = head2;
    while (temp != NULL) {
        if (nodeSet.find(temp) != nodeSet.end()) {
            return temp; // Intersection found
        }
        temp = temp->next;
    }
    return NULL; // No intersection
}

```
###### using stack
```c++
#include <bits/stdc++.h>
using namespace std;

// Definition of singly linked list node
struct Node {
    int data;
    Node* next;
    Node(int val) : data(val), next(NULL) {}
};

Node* getIntersectionNode(Node* head1, Node* head2) {
    stack<Node*> s1, s2;
    // Push all nodes of list 1 into stack s1
    while (head1 != NULL) {
        s1.push(head1);
        head1 = head1->next;
    }
    // Push all nodes of list 2 into stack s2
    while (head2 != NULL) {
        s2.push(head2);
        head2 = head2->next;
    }
    Node* intersection = NULL;
    // Compare the top nodes of both stacks
    while (!s1.empty() && !s2.empty() && s1.top() == s2.top()) {
        intersection = s1.top();
        s1.pop();
        s2.pop();
    }
    return intersection;
}

```
###### approach 3
```c++
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode(int x) : val(x), next(NULL) {}
 * };
 */
class Solution {
public:
    ListNode* getIntersectionNode(ListNode* headA, ListNode* headB) {
        int len1 = 0, len2 = 0;
        ListNode* temp1 = headA;
        ListNode* temp2 = headB;
        // Count the length of the first list
        while (temp1 != NULL) {
            len1++;
            temp1 = temp1->next;
        }
        // Count the length of the second list
        while (temp2 != NULL) {
            len2++;
            temp2 = temp2->next;
        }
        int diff = abs(len1 - len2);
        // Reset pointers to heads
        temp1 = headA;
        temp2 = headB;
        // Move the pointer of the longer list ahead by 'diff' nodes
        if (len1 > len2) {
            for (int i = 0; i < diff; i++) {
                temp1 = temp1->next;
            }
        } else {
            for (int i = 0; i < diff; i++) {
                temp2 = temp2->next;
            }
        }
        // Traverse both lists together and check for intersection
        while (temp1 != NULL && temp2 != NULL) {
            if (temp1 == temp2) {
                return temp1; // Intersection point
            }
            temp1 = temp1->next;
            temp2 = temp2->next;
        }
        return NULL; // No intersection
    }
};

```