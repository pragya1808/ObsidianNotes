

## *Problem statement*
https://www.geeksforgeeks.org/problems/vertical-sum/1
## *Approach*
We can do an inorder traversal and hash the column. We call
VerticalSumlnBinaryTreefroot, 0) which means the root is at column 0. While doing the traversal,
hash the column and increase its value by root → data.
### 🧩 The Context:

You have an `unordered_map<int, int> res`, where:
- The key represents the **column number** (e.g. -2, -1, 0, 1, 2).
- The value is the **sum** of all nodes in that vertical column.
![[Pasted image 20250705182741.png]]

But an **unordered_map** does **not store keys in sorted order**.  
We need to return the **vertical sums from leftmost column to rightmost column**, so we must sort the keys.

## *Code*
```c++
#include <unordered_map>
#include <vector>
using namespace std;

class Solution {
public:
    void helper(Node *root, int column, unordered_map<int, int> &map) {
        if (root == NULL)
            return;

        helper(root->left, column - 1, map);   // FIXED
        map[column] += root->data;
        helper(root->right, column + 1, map);  // FIXED
    }

    vector<int> verticalSum(Node *root) {
        unordered_map<int, int> res;
        helper(root, 0, res);

        // To return result in left-to-right column order,
        // convert unordered_map to ordered result
        vector<int> result;

        // First, extract keys and sort
        vector<int> keys;
        for (auto& it : res) {
            keys.push_back(it.first);
        }
        sort(keys.begin(), keys.end());

        for (int col : keys) {
            result.push_back(res[col]);
        }

        return result;
    }
};
```


