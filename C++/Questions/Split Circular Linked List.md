

## *Problem statement*
https://www.geeksforgeeks.org/problems/split-a-circular-linked-list-into-two-halves/1
## *Approach*

## *Code*
```c++
class Solution {
  public:
    pair<Node *, Node *> splitList(Node *head) {
    pair<Node *, Node *> p;

    // Edge case: empty or single node circular list
    if (head == NULL || head->next == head) {
        p.first = head;
        p.second = head;
        return p;
    }

    Node* slow = head;
    Node* fast = head;

    // Move fast by 2 and slow by 1 until fast reaches end
    while (fast->next != head && fast->next->next != head) {
        slow = slow->next;
        fast = fast->next->next;
    }

    // For even nodes, move fast one more step
    if (fast->next->next == head)
        fast = fast->next;

    // Setup the two halves
    Node* head1 = head;
    Node* head2 = slow->next;

    // Break the list into two halves
    fast->next = head2;
    slow->next = head1;

    p.first = head1;
    p.second = head2;
    return p;
}

};
```


