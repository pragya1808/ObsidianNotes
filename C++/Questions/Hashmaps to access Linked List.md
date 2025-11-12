![[Pasted image 20250618144837.png]]
```c++
#include <iostream>
#include <unordered_map>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x) : val(x), next(nullptr) {}
};

int main() {
    // Creating a simple linked list: 10 -> 20 -> 30
    ListNode* head = new ListNode(10);
    head->next = new ListNode(20);
    head->next->next = new ListNode(30);

    // Hash table to store (index -> node) mapping
    unordered_map<int, ListNode*> nodeMap;

    ListNode* current = head;
    int index = 0;
    while (current) {
        nodeMap[index] = current;
        current = current->next;
        index++;
    }

    // Accessing the 2nd node (index 1) in O(1)
    cout << "Node at index 1: " << nodeMap[1]->val << endl; // Output: 20

    return 0;
}

```