

## *Problem statement*
https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/submissions/
## *Approach*
![[Pasted image 20250622234339.png]]
## *Code*
```c++
#include <iostream>
#include <stack>
using namespace std;

string removeDuplicates(string s) {
    stack<char> st;
    for (char c : s) {
        if (!st.empty() && st.top() == c) {
            st.pop(); // remove duplicate
        } else {
            st.push(c);
        }
    }

    // Build the final string from the stack
    string result;
    while (!st.empty()) {
        result += st.top();
        st.pop();
    }
    reverse(result.begin(), result.end());
    return result;
}

int main() {
    string s = "abbaca";
    cout << "Final string: " << removeDuplicates(s) << endl;
    return 0;
}

```


